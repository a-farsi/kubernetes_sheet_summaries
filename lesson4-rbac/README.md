# RBAC et ServiceAccounts dans Kubernetes

Fiche de référence pour la CKS : comprendre qui peut faire quoi dans un cluster, le configurer, le vérifier et le sécuriser.

## Sommaire

1. [Les bases du RBAC](#1-les-bases-du-rbac)
2. [Écrire un Role](#2-écrire-un-role)
3. [Associer un Role à un sujet](#3-associer-un-role-à-un-sujet)
4. [Le ServiceAccount et le Pod](#4-le-serviceaccount-et-le-pod)
5. [Le token](#5-le-token)
6. [Vérifier et sécuriser](#6-vérifier-et-sécuriser)
7. [Exercices](#7-exercices)
8. [Aide-mémoire](#8-aide-mémoire)

## L'essentiel en un schéma

```
Humain --> User / Group ------> RoleBinding --> Role --> droits
Pod -----> ServiceAccount ----> RoleBinding --> Role --> droits
```

Un humain prouve son identité avec un certificat client ou un token OIDC. Un Pod la prouve avec le token de son ServiceAccount.

---

## 1. Les bases du RBAC

Le RBAC répond à une question : **qui** peut faire **quoi**, et **où** ?

| Élément | Question | Exemple |
|---|---|---|
| Sujet | Qui ? | User, Group ou ServiceAccount |
| Role | Quoi ? | Lire les Pods |
| RoleBinding | Le lien entre les deux | Donne ce Role à ce sujet |

### Un namespace ou tout le cluster ?

| | Un namespace | Tout le cluster |
|---|---|---|
| Permissions | Role | ClusterRole |
| Liaison | RoleBinding | ClusterRoleBinding |

Deux cas à connaître :

- Les ressources sans namespace (nodes, persistentvolumes, storageclasses...) demandent un **ClusterRole** et un ClusterRoleBinding.
- Un **RoleBinding peut référencer un ClusterRole**. Les droits sont alors limités au namespace du RoleBinding. C'est pratique pour réutiliser les mêmes droits dans plusieurs namespaces.

### La règle d'or

Tout est **interdit par défaut** et les droits **s'additionnent**. Il n'existe pas de règle « deny » : pour retirer un droit, il faut trouver le binding qui le donne.

---

## 2. Écrire un Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: app-role
  namespace: prod
rules:
  # Consulter les Pods et leurs logs
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]

  # Consulter et modifier les Deployments
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "update", "patch"]

  # Lire un seul Secret précis
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["app-tls"]
    verbs: ["get"]
```

Chaque règle se lit comme une phrase : « autoriser ces **verbes** sur ces **ressources** de ce **groupe d'API** ».

### `apiGroups` : dans quelle famille d'API ?

| Valeur | Ressources courantes |
|---|---|
| `""` (groupe core) | pods, services, secrets, configmaps, serviceaccounts |
| `"apps"` | deployments, replicasets, statefulsets, daemonsets |
| `"batch"` | jobs, cronjobs |
| `"networking.k8s.io"` | networkpolicies, ingresses |
| `"rbac.authorization.k8s.io"` | roles, rolebindings |
| `"cert-manager.io"` | certificates (exemple de CRD) |
| `"*"` | Tous les groupes : **à éviter** |

Pour trouver le groupe, regarde la colonne `APIVERSION` et garde ce qui est **avant le `/`**. S'il n'y a pas de `/`, c'est `""`.

```bash
kubectl api-resources | grep -E "^(NAME|pods|deployments|ingresses) "
```

### `resources` : sur quel type d'objet ?

- Toujours au **pluriel** et en minuscules.
- Les sous-ressources s'écrivent à part : `pods` ne donne accès ni à `pods/log`, ni à `pods/exec`.

### `verbs` : quelles actions ?

| Besoin | Verbes |
|---|---|
| Lecture | `get`, `list`, `watch` |
| Écriture | `create`, `update`, `patch` |
| Suppression | `delete`, `deletecollection` |

> **Attention** : `list` renvoie les objets **avec leur contenu**. Sur des Secrets, il est aussi sensible que `get`.

### `resourceNames` : sur quel objet précis ?

Ce champ est facultatif. Sans lui, la règle vaut pour tous les objets du type. Il ne peut pas limiter `create`.

### Aller vite à l'examen

```bash
kubectl create role app-role -n prod --verb=get,list,watch \
  --resource=pods,pods/log --dry-run=client -o yaml > role.yaml
```

---

## 3. Associer un Role à un sujet

```bash
# À un utilisateur
kubectl create rolebinding alice-binding -n prod \
  --role=app-role --user=alice

# À un groupe
kubectl create rolebinding devs-binding -n prod \
  --role=app-role --group=devs

# À un ServiceAccount, sous la forme namespace:nom
kubectl create rolebinding sa-binding -n prod \
  --role=app-role --serviceaccount=prod:app-sa
```

En YAML, un seul RoleBinding peut regrouper plusieurs sujets :

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-binding
  namespace: prod
subjects:
  - kind: User
    name: alice
    apiGroup: rbac.authorization.k8s.io
  - kind: Group
    name: devs
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: app-sa
    namespace: prod
roleRef:
  kind: Role
  name: app-role
  apiGroup: rbac.authorization.k8s.io
```

`roleRef` est **immuable** : pour changer de Role, supprime le binding et recrée-le.

### D'où viennent les Users et les Groups ?

Kubernetes ne les stocke pas : `kubectl create user` n'existe pas. Il lit ces noms au moment de l'authentification.

| Source | User | Group |
|---|---|---|
| Certificat client | Champ `CN` | Champ `O` |
| OIDC (Keycloak, par exemple) | Un champ du token | Un champ du token |

Kubernetes ne vérifie donc pas le nom écrit dans un binding. Si tu écris `alcie` au lieu de `alice`, il n'y a aucune erreur, mais Alice n'a aucun droit.

**Préfère les groupes** : quand quelqu'un change d'équipe, tu changes son groupe, pas les bindings.

---

## 4. Le ServiceAccount et le Pod

Un ServiceAccount est l'identité d'une **application**. Il ne sert à rien tant qu'un Pod ne l'utilise pas.

```bash
kubectl create serviceaccount app-sa -n prod
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  namespace: prod                # même namespace que le ServiceAccount
spec:
  serviceAccountName: app-sa     # le lien est ici
  containers:
    - name: app
      image: alpine/k8s:1.34.0   # contient kubectl, tag à adapter
      command: ["sleep", "infinity"]
```

Dans un Deployment, le champ se place dans `spec.template.spec` :

```bash
kubectl set serviceaccount deployment/app app-sa -n prod
```

### Quand une application en a-t-elle besoin ?

Seulement si elle parle à l'**API Kubernetes** : Ingress controller, Prometheus, Argo CD, cert-manager. Une API métier qui parle à sa base de données n'en a généralement pas besoin.

### Le ServiceAccount `default`

Chaque namespace en a un. Un Pod sans `serviceAccountName` l'utilise. **Ne donne jamais de droits à `default`** : tous ces Pods en hériteraient.

### Peut-on associer un Pod à un User ?

**Non.** Un Pod n'a qu'une identité possible : son ServiceAccount. Pour donner les mêmes droits à Alice et à un Pod, associe le même Role aux deux.

Deux confusions fréquentes :

- Un Pod créé par Alice **n'hérite pas** des droits d'Alice.
- `runAsUser` désigne l'utilisateur **Linux** du conteneur. Il n'a aucun rapport avec le RBAC.

---

## 5. Le token

### À quoi sert-il ?

C'est la **carte d'identité du Pod**. L'application l'envoie à l'API server à chaque requête. C'est un JWT signé, qui contient notamment :

| Champ | Signification | Exemple |
|---|---|---|
| `sub` | L'identité | `system:serviceaccount:prod:app-sa` |
| `aud` | Le destinataire prévu | L'API server |
| `exp` | La date d'expiration | Un horodatage |

**Il ne contient pas les droits.** Le RBAC les vérifie à chaque requête : si tu modifies le Role, l'effet est immédiat, sans nouveau token.

### Où le trouver ?

Dans le Pod, sous `/var/run/secrets/kubernetes.io/serviceaccount/` :

| Fichier | Rôle |
|---|---|
| `token` | Prouve l'identité du Pod |
| `ca.crt` | Permet de vérifier l'API server |
| `namespace` | Le namespace du Pod |

```bash
# Depuis l'intérieur du Pod
D=/var/run/secrets/kubernetes.io/serviceaccount
curl --cacert $D/ca.crt -H "Authorization: Bearer $(cat $D/token)" \
  https://kubernetes.default.svc/api/v1/namespaces/prod/pods
```

### Et pour un User ?

Un RoleBinding **ne génère jamais de token**. Il associe des droits à un nom, c'est tout.

| | ServiceAccount | User |
|---|---|---|
| Qui fournit l'identifiant ? | Kubernetes | Un administrateur ou un système externe |
| Quel identifiant ? | Token JWT | Certificat client ou token OIDC |
| Où le trouver ? | Dans le Pod | En général via le kubeconfig |

### Secret et token : quel lien ?

Le **token est le contenu**, le **Secret est une boîte** qui peut le stocker. Un token peut exister sans Secret.

| | Avant Kubernetes 1.24 | Depuis 1.24 |
|---|---|---|
| Création d'un ServiceAccount | Crée un Secret avec un token | Ne crée plus de Secret |
| Expiration du token | **Jamais** | Oui, renouvelé par le kubelet |
| Lié au Pod | Non | Oui, invalide si le Pod est supprimé |
| Lisible avec `kubectl get secret` | Oui | Non |

Pour obtenir un token temporaire à la main :

```bash
kubectl create token app-sa -n prod --duration=1h
```

---

## 6. Vérifier et sécuriser

### Tester les droits

```bash
# Un utilisateur
kubectl auth can-i list pods -n prod --as=alice

# Un groupe : --as reste obligatoire
kubectl auth can-i list pods -n prod --as=bob --as-group=devs

# Un ServiceAccount
kubectl auth can-i list pods -n prod \
  --as=system:serviceaccount:prod:app-sa

# Une sous-ressource
kubectl auth can-i get pods --subresource=log -n prod --as=alice

# Tous les droits d'un sujet
kubectl auth can-i --list -n prod \
  --as=system:serviceaccount:prod:app-sa

# Et moi, qui suis-je ?
kubectl auth whoami
```

### Ne pas monter le token quand il est inutile

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: prod
automountServiceAccountToken: false
```

Ce champ existe aussi dans la `spec` du Pod, qui est **prioritaire** sur le ServiceAccount.

### L'escalade de privilèges par les Pods

Celui qui peut **créer un Pod** peut utiliser **n'importe quel ServiceAccount du namespace**, et monter ses Secrets. Un utilisateur aux droits limités peut donc récupérer ceux d'un ServiceAccount puissant.

La parade : limiter la création de Pods et ne pas laisser de ServiceAccount puissant dans un namespace partagé.

### Les droits à surveiller

| Droit | Risque |
|---|---|
| `*` dans les verbes ou les ressources | Couvre aussi ce qui sera ajouté plus tard |
| `cluster-admin` | Contrôle total du cluster |
| `escalate`, `bind` sur les roles | Permet de s'accorder plus de droits |
| `impersonate` | Permet d'agir au nom d'un autre |
| `get`, `list`, `watch` sur `secrets` | Lecture des mots de passe et des clés |
| `create` sur `pods` | Utilisation des ServiceAccounts du namespace |
| `create` sur `pods/exec` | Exécution de commandes dans les Pods |
| `create` sur `serviceaccounts/token` | Génération de tokens |

Le groupe `system:masters` **contourne le RBAC** : aucun binding ne peut le limiter.

### Faire un audit rapide

```bash
# Qui est cluster-admin ?
kubectl get clusterrolebindings -o json | jq -r '
  .items[] | select(.roleRef.name=="cluster-admin")
  | .metadata.name as $b | .subjects[]?
  | "\($b): \(.kind) \(.name)"'

# Reste-t-il d'anciens tokens permanents ?
kubectl get secrets -A \
  --field-selector type=kubernetes.io/service-account-token
```

Supprimer un de ces Secrets **invalide aussitôt** son token. Vérifie d'abord qu'aucun outil ne l'utilise.

### Les erreurs fréquentes

| Erreur | Correction |
|---|---|
| `apiGroups: ["v1"]` ou `["core"]` | `[""]` |
| `apiGroups: ["apps/v1"]` | `["apps"]`, jamais la version |
| `resources: ["pod"]` | `["pods"]`, au pluriel |
| `--serviceaccount=app-sa` | `--serviceaccount=prod:app-sa` |
| `--as=app-sa` | `--as=system:serviceaccount:prod:app-sa` |
| Role et RoleBinding dans des namespaces différents | Les mettre dans le même |

> Les trois premières sont piégeuses : appliqué en YAML, le Role est créé **sans erreur**, mais ne donne aucun droit. Teste toujours avec `kubectl auth can-i`.

---

## 7. Exercices

Prépare d'abord le namespace :

```bash
kubectl create namespace prod
```

### Exercice 1 : le moindre privilège

Crée un ServiceAccount `viewer` dans `prod`, qui peut seulement lire les Pods. Prouve qu'il ne peut pas lire les Secrets.

<details>
<summary>Solution</summary>

```bash
kubectl create serviceaccount viewer -n prod
kubectl create role pod-viewer -n prod \
  --verb=get,list,watch --resource=pods
kubectl create rolebinding viewer-binding -n prod \
  --role=pod-viewer --serviceaccount=prod:viewer

SA=system:serviceaccount:prod:viewer
kubectl auth can-i list pods -n prod --as=$SA       # yes
kubectl auth can-i list secrets -n prod --as=$SA    # no
```

</details>

### Exercice 2 : trouver l'erreur

Ce Role est créé sans erreur, mais `list deployments` est refusé. Pourquoi ?

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deploy-viewer
  namespace: prod
rules:
  - apiGroups: [""]
    resources: ["deployments"]
    verbs: ["get", "list"]
```

<details>
<summary>Solution</summary>

Les Deployments sont dans le groupe `apps`, pas dans le groupe core. Il faut écrire `apiGroups: ["apps"]`.

</details>

### Exercice 3 : créer l'utilisatrice Alice

Donne à Alice, membre du groupe `devs`, un accès au cluster par certificat. Le groupe doit pouvoir lire les Pods de `prod`.

<details>
<summary>Solution</summary>

```bash
# 1. Clé privée et demande de signature
openssl genrsa -out alice.key 2048
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice/O=devs"

# 2. Demande envoyée à Kubernetes
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: alice
spec:
  request: $(base64 -w0 < alice.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF

# 3. Approbation et récupération du certificat
kubectl certificate approve alice
kubectl get csr alice -o jsonpath='{.status.certificate}' \
  | base64 -d > alice.crt

# 4. Droits donnés au groupe
kubectl create role devs-pods -n prod \
  --verb=get,list,watch --resource=pods
kubectl create rolebinding devs-pods-binding -n prod \
  --role=devs-pods --group=devs

# 5. Kubeconfig (adapter le nom du cluster : kubectl config get-clusters)
kubectl config set-credentials alice --embed-certs=true \
  --client-certificate=alice.crt --client-key=alice.key
kubectl config set-context alice --cluster=kubernetes --user=alice

# 6. Test
kubectl --context=alice get pods -n prod       # autorisé
kubectl --context=alice get secrets -n prod    # Forbidden
```

Si le certificat est vide à l'étape 3, attends une seconde et relance la commande.

</details>

### Exercice 4 : un Pod sans token

Lance un Pod qui ne reçoit aucun token, et prouve-le.

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-token
  namespace: prod
spec:
  automountServiceAccountToken: false
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
```

```bash
kubectl exec -n prod no-token -- \
  ls /var/run/secrets/kubernetes.io/serviceaccount
# No such file or directory
```

</details>

---

## 8. Aide-mémoire

| Je veux... | Commande |
|---|---|
| Créer un ServiceAccount | `kubectl create sa NOM -n NS` |
| Créer un Role | `kubectl create role NOM -n NS --verb=... --resource=...` |
| Le lier à un User | `kubectl create rolebinding NOM -n NS --role=R --user=U` |
| Le lier à un Group | `kubectl create rolebinding NOM -n NS --role=R --group=G` |
| Le lier à un ServiceAccount | `kubectl create rolebinding NOM -n NS --role=R --serviceaccount=NS:SA` |
| Tester un droit | `kubectl auth can-i VERBE RESSOURCE -n NS --as=SUJET` |
| Obtenir un token | `kubectl create token SA -n NS` |
| Trouver un groupe d'API | `kubectl api-resources` |

**Documentation officielle**

- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [ServiceAccounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Bonnes pratiques RBAC](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
