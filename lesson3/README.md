# Comprendre TLS, d'OpenSSL à Kubernetes

Fiche de révision pour la CKS. Chaque partie s'appuie sur la précédente. Si tu es pressé, lis la partie 4, puis la partie 7.

**Sommaire**

1. Le problème à résoudre
2. Les bases du chiffrement
3. Le certificat TLS
4. L'échange entre un client et un serveur
5. Créer un certificat avec OpenSSL
6. Utiliser le certificat dans Kubernetes
7. Synthèse et pièges
8. Exercices pratiques

---

## 1. Le problème à résoudre

Tu es dans un café et tu te connectes à `mabanque.fr` par le Wi-Fi. Un pirate sur le même réseau peut faire deux choses :

- **Lire** ce que tu envoies, par exemple ton mot de passe.
- **Se faire passer** pour la banque et te répondre à sa place.

Le chiffrement règle le premier problème, mais pas le second : une conversation parfaitement chiffrée avec un pirate reste une conversation avec un pirate.

TLS répond aux deux : il **vérifie à qui tu parles**, puis il **chiffre** la conversation.

---

## 2. Les bases du chiffrement

### Encoder n'est pas chiffrer

| | Encodage (base64) | Chiffrement |
|---|---|---|
| But | Transporter des données | Les cacher |
| Clé nécessaire pour relire | Non | Oui |
| Protège un secret | **Non** | Oui |

```bash
echo -n 'S3cret' | base64            # UzNjcmV0
echo -n 'UzNjcmV0' | base64 -d       # S3cret : aucune clé demandée
```

C'est pour cela qu'un Secret Kubernetes n'est pas protégé par le base64.

### Deux familles de chiffrement

- **Symétrique** : la même clé chiffre et déchiffre. C'est rapide, mais il faut que les deux côtés obtiennent cette clé sans se la faire voler.
- **Asymétrique** : deux clés liées. La **clé publique** se donne à tout le monde, la **clé privée** ne quitte jamais son propriétaire.

TLS utilise l'asymétrique pour prouver l'identité, puis le symétrique pour chiffrer les données.

### La signature numérique, l'idée centrale

- La **clé privée** crée une signature.
- La **clé publique** permet de vérifier cette signature, mais pas d'en créer une.

Si une signature est valide, elle a donc été faite par le détenteur de la clé privée.

---

## 3. Le certificat TLS

### À quoi il sert

Un certificat est une **carte d'identité** pour un serveur. Il affirme :

> « Cette clé publique appartient bien à `app.example.com`. »

### Ce qu'il contient

- La clé publique du serveur
- Les noms de domaine couverts (champ **SAN**)
- Les dates de validité
- Le nom de l'autorité qui l'a émis, et sa signature

### Le rôle de la CA

N'importe qui peut fabriquer un certificat. Ce qui lui donne de la valeur, c'est la signature d'une **autorité de certification** (CA) en qui le client a déjà confiance. Les navigateurs et les systèmes ont une liste de CA de confiance intégrée.

### Public ou secret ?

| Fichier | Contenu | Peut-on le partager ? |
|---|---|---|
| `tls.crt` | Certificat, avec la clé publique | Oui, il est envoyé à chaque client |
| `tls.key` | Clé privée | **Jamais** |
| `ca.crt` | Certificat de la CA | Oui |
| `ca.key` | Clé privée de la CA | **Surtout pas** : elle permet de créer des certificats de confiance |

---

## 4. L'échange entre un client et un serveur

L'erreur classique est de croire que le client envoie un certificat avec sa requête. En HTTPS classique, **c'est le serveur qui envoie le sien**.

### Étape A : vérifier l'identité

- **Client** : « Bonjour, je veux parler à `app.example.com`. »
- **Serveur** : « Voici mon certificat, et une signature que je viens de faire avec ma clé privée. »
- **Client** : « La CA est fiable, le nom et les dates sont bons, la signature correspond. C'est bien toi. »

### Étape B : discuter en secret

- Pendant ces premiers messages, les deux côtés calculent une même **clé de session** temporaire, sans jamais l'envoyer sur le réseau.
- Toutes les données sont ensuite chiffrées avec cette clé.

```
Client                                Serveur (tls.crt + tls.key)
  | ---- Bonjour ----------------------> |
  | <--- Certificat + signature -------- |
  |      Vérifie CA, nom, dates,         |
  |      signature                       |
  | <=== Données chiffrées ============> |   clé de session
```

### Et si un attaquant intercepte le certificat ?

Rien de grave : il est public. Sans la clé privée, il ne peut pas produire la signature de l'étape A.

Si la **clé privée** est volée, en revanche, il peut se faire passer pour ton site. Il faut révoquer le certificat et repartir avec une **nouvelle** clé.

### TLS classique et mTLS

| | TLS classique | mTLS |
|---|---|---|
| Le serveur prouve son identité | Oui | Oui |
| Le client prouve son identité | Non | Oui, avec **son** certificat et **sa** clé |
| Exemple | Site derrière un Ingress | `kubectl` vers l'API server, API server vers etcd |

Dans un kubeconfig admin de kubeadm, l'API server lit ton identité dans le certificat client : `CN` donne l'utilisateur et `O` le groupe. Le **RBAC** décide ensuite de ce que tu as le droit de faire.

---

## 5. Créer un certificat avec OpenSSL

### Autosigné, en deux étapes

Tu signes ton certificat avec ta propre clé. C'est parfait pour un labo ou l'examen.

```bash
# 1. La clé privée
openssl genrsa -out tls.key 2048

# 2. Le certificat, signé avec cette clé
openssl req -x509 -new -key tls.key -out tls.crt -days 365 \
  -subj "/CN=app.example.com" \
  -addext "subjectAltName=DNS:app.example.com"
```

### Autosigné, en une seule commande

```bash
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout tls.key -out tls.crt -days 365 \
  -subj "/CN=app.example.com" \
  -addext "subjectAltName=DNS:app.example.com"
```

| Option | Ce qu'elle fait |
|---|---|
| `-x509` | Produit un certificat autosigné au lieu d'une demande (CSR) |
| `-key` | Utilise une clé **existante** |
| `-newkey rsa:2048` | Crée une **nouvelle** clé |
| `-nodes` | Ne protège pas la clé par mot de passe (`-noenc` depuis OpenSSL 3) |
| `-addext "subjectAltName=..."` | Ajoute les domaines vérifiés par les clients modernes |

### En PROD : passer par une CA

Tu envoies à la CA une **demande de signature** (CSR), jamais ta clé privée.

```bash
# 1. La clé privée, qui reste chez toi
openssl genrsa -out tls.key 2048

# 2. La demande : pas de -x509 ici
openssl req -new -key tls.key -out tls.csr \
  -subj "/CN=app.example.com" \
  -addext "subjectAltName=DNS:app.example.com"
```

Ensuite, selon le cas :

- **CA publique** (Let's Encrypt, DigiCert) : tu prouves que tu contrôles le domaine, puis tu reçois le certificat.
- **CA interne** : son administrateur signe la demande.

```bash
# Côté CA. -copy_extensions garde le SAN (OpenSSL 3 ou plus)
openssl x509 -req -in tls.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out tls.crt -days 365 -copy_extensions copy
```

Sur Kubernetes, en production, **cert-manager** automatise généralement l'émission et le renouvellement.

### Vérifier un certificat

```bash
# Lire son contenu (sujet, dates, SAN)
openssl x509 -in tls.crt -noout -text

# Est-il signé par cette CA ?
openssl verify -CAfile ca.crt tls.crt

# La clé correspond-elle au certificat ? Aucune sortie = oui
diff <(openssl pkey -in tls.key -pubout) \
     <(openssl x509 -in tls.crt -noout -pubkey)
```

---

## 6. Utiliser le certificat dans Kubernetes

### Le Secret de type `kubernetes.io/tls`

```bash
kubectl create secret tls app-tls --cert=tls.crt --key=tls.key -n prod
```

- `kubectl` encode les fichiers en base64 : **ne les encode pas toi-même** avant.
- Le Secret contient toujours deux clés, `tls.crt` et `tls.key`.
- Ce type **n'ajoute aucune protection** par rapport à un Secret ordinaire.

### Ingress et Ingress controller

- **L'Ingress** est la règle : quel domaine va vers quel Service.
- **L'Ingress controller** est le programme qui applique cette règle. Sans lui, l'Ingress existe mais ne fait rien.

### Cas 1 : l'Ingress controller gère le TLS

C'est le cas le plus fréquent.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app
  namespace: prod              # même namespace que le Secret
spec:
  ingressClassName: nginx      # à adapter : kubectl get ingressclass
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app
                port:
                  number: 80
```

Le trafic est chiffré jusqu'au controller, puis continue souvent en HTTP simple jusqu'au Pod.

### Cas 2 : le Pod gère lui-même le TLS

À choisir quand le trafic doit rester chiffré jusqu'au Pod. Exemple avec Spring Boot 2.7 ou plus :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
  namespace: prod
spec:
  containers:
    - name: api
      image: mon-app-spring:1.0        # à remplacer
      ports:
        - containerPort: 8443
      env:
        - name: SERVER_PORT
          value: "8443"
        - name: SERVER_SSL_CERTIFICATE
          value: /etc/tls/tls.crt
        - name: SERVER_SSL_CERTIFICATE_PRIVATE_KEY
          value: /etc/tls/tls.key
      volumeMounts:
        - name: tls
          mountPath: /etc/tls
          readOnly: true
  volumes:
    - name: tls
      secret:
        secretName: app-tls
```

Le kubelet monte le Secret sous forme de fichiers, déjà décodés du base64.

### Protéger la clé privée

Par défaut, les Secrets **ne sont pas chiffrés dans etcd**. Deux protections se complètent.

**1. Le RBAC** : limite qui peut lire les Secrets. Attention, celui qui peut créer un Pod dans le namespace peut aussi monter le Secret et le lire.

```bash
kubectl auth can-i get secrets -n prod --as=system:serviceaccount:prod:default
```

**2. Le chiffrement dans etcd** :

```yaml
# /etc/kubernetes/enc/enc.yaml
# Générer la clé avec : head -c 32 /dev/urandom | base64
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: ["secrets"]
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <CLE_BASE64>
      - identity: {}
```

Dans `/etc/kubernetes/manifests/kube-apiserver.yaml` :

```yaml
# à ajouter dans la commande
- --encryption-provider-config=/etc/kubernetes/enc/enc.yaml

# à ajouter dans volumeMounts
- name: enc
  mountPath: /etc/kubernetes/enc
  readOnly: true

# à ajouter dans volumes
- name: enc
  hostPath:
    path: /etc/kubernetes/enc
    type: Directory
```

Une fois l'API server redémarré, réécris les Secrets existants, car seules les nouvelles écritures sont chiffrées :

```bash
kubectl get secrets -A -o json | kubectl replace -f -
```

---

## 7. Synthèse et pièges

### Qui fait quoi ?

| Élément | Question à laquelle il répond |
|---|---|
| Certificat | Qui prétends-tu être, et qui le garantit ? |
| Clé privée | Peux-tu le prouver ? |
| Clé de session | Comment discuter sans être lus ? |
| RBAC | Qu'as-tu le droit de faire dans le cluster ? |

### Les pièges à éviter

| Piège | À retenir |
|---|---|
| « Le base64 protège mon Secret » | Faux, il se décode sans clé |
| « Un certificat autosigné ne chiffre pas » | Faux, il chiffre, mais personne ne garantit l'identité |
| Oublier le SAN | Les clients modernes ignorent le CN |
| Secret et Ingress dans des namespaces différents | L'Ingress ne trouvera pas le certificat |
| `identity` placé en premier dans `EncryptionConfiguration` | Les nouveaux Secrets sont écrits en clair |
| Oublier de réécrire les anciens Secrets | Ils restent en clair dans etcd |
| Modifier `kube-apiserver.yaml` sans copie | Fais une sauvegarde **hors** du dossier `manifests` |

### Si l'API server ne redémarre pas

`kubectl` ne répond plus, donc regarde directement sur le nœud :

```bash
crictl ps -a | grep kube-apiserver
crictl logs <id-du-conteneur>
journalctl -u kubelet | tail -50
```

---

## 8. Exercices pratiques

Essaie d'abord sans regarder la solution.

### Exercice 1 : voir TLS fonctionner

Avec un certificat autosigné pour `app.example.com`, lance un serveur HTTPS local et connecte-toi avec `curl`.

<details>
<summary>Solution</summary>

```bash
# Terminal 1 : le serveur a besoin du certificat ET de la clé
openssl s_server -cert tls.crt -key tls.key -accept 8443 -www

# Terminal 2 : le client n'a besoin que du certificat
curl -v --cacert tls.crt --resolve app.example.com:8443:127.0.0.1 \
  https://app.example.com:8443
```

Sans `--cacert tls.crt`, `curl` refuse : aucune CA connue ne garantit ce certificat.

</details>

### Exercice 2 : jouer le rôle de la CA

Crée une CA de labo, puis signe avec elle un certificat pour `app.example.com`.

<details>
<summary>Solution</summary>

```bash
# La CA
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout ca.key -out ca.crt -days 3650 -subj "/CN=Lab CA"

# La clé et la demande du serveur
openssl genrsa -out tls.key 2048
openssl req -new -key tls.key -out tls.csr \
  -subj "/CN=app.example.com" \
  -addext "subjectAltName=DNS:app.example.com"

# La signature par la CA
openssl x509 -req -in tls.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out tls.crt -days 365 -copy_extensions copy

# Le contrôle
openssl verify -CAfile ca.crt tls.crt      # tls.crt: OK
```

</details>

### Exercice 3 : prouver qu'un Secret est chiffré, ou non

Crée un Secret, puis lis-le directement dans etcd.

<details>
<summary>Solution</summary>

```bash
kubectl create secret generic db --from-literal=password=S3cret

ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/db | hexdump -C
```

- `S3cret` est lisible : le Secret n'est pas chiffré.
- La valeur commence par `k8s:enc:aescbc:v1:key1:` : il est chiffré.

</details>

### Exercice 4 : retrouver ton identité dans le kubeconfig

Affiche le `CN` et le `O` du certificat client que `kubectl` utilise.

<details>
<summary>Solution</summary>

```bash
kubectl config view --raw \
  -o jsonpath='{.users[0].user.client-certificate-data}' \
  | base64 -d | openssl x509 -noout -subject
```

</details>
