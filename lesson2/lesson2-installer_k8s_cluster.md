# 01 — Les bases pratiques de la sécurité Kubernetes (Préparation CKS)

> **Objectif** : Savoir déployer son propre cluster de lab avec `kubeadm`, maîtriser les réflexes fondamentaux en ligne de commande pour cartographier un cluster, comprendre le flux d'une requête API, et auditer sa configuration avec `kube-bench` selon le CIS Kubernetes Benchmark.

---

## 1. Installer un cluster Kubernetes de lab avec `kubeadm`

Avant de sécuriser un cluster, il est essentiel de comprendre comment il est assemblé. L'outil **`kubeadm`** déploie un cluster conforme aux standards de l'examen CKS (1 nœud `control-plane` + 1 ou plusieurs nœuds `worker` sous Ubuntu 22.04/24.04).

### Étape 1 : Prérequis système (Sur TOUS les nœuds)

1. **Désactiver le swap** (obligatoire pour `kubelet`) :
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

```


2. **Charger les modules noyau et activer le routage IP** :
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

```


3. **Installer et configurer `containerd`** (le *Container Runtime*) :
```bash
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null

# Indispensable : utiliser systemd comme cgroup driver
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

```



### Étape 2 : Installer `kubelet`, `kubeadm` et `kubectl` (Sur TOUS les nœuds)

```bash
sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Ajouter le dépôt officiel Kubernetes (exemple pour la v1.30)
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

```

### Étape 3 : Initialiser le Control Plane (Uniquement sur le nœud Master)

```bash
# Remplacer 192.168.1.10 par l'IP de votre nœud control-plane
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=192.168.1.10

```

Configurez ensuite `kubectl` pour votre utilisateur courant :

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

```

Installez un plugin réseau (**CNI**) comme **Calico** (indispensable pour que les nœuds passent à l'état `Ready`) :

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml

```

### Étape 4 : Joindre les Worker Nodes (Uniquement sur les Workers)

Exécutez la commande `kubeadm join` affichée à la fin du `kubeadm init` :

```bash
sudo kubeadm join 192.168.1.10:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>

```

> **Astuce** : Si vous avez perdu la commande, regénérez-la depuis le Control Plane avec : `kubeadm token create --print-join-command`.

Vérifiez l'état final du cluster :

```bash
kubectl get nodes -o wide

```

---

## 2. Cartographier un cluster en 2 minutes

Sur un cluster installé avec `kubeadm`, les composants du Control Plane tournent en tant que **Static Pods** gérés directement par `kubelet`.

### Lister les Static Pods et trouver leurs fichiers YAML

```bash
kubectl get pods -n kube-system -o wide
ls -la /etc/kubernetes/manifests/

```

Vous y trouverez :

* `kube-apiserver.yaml`
* `etcd.yaml`
* `kube-controller-manager.yaml`
* `kube-scheduler.yaml`

> **Réflexe CKS** : Toute modification dans `/etc/kubernetes/manifests/*.yaml` déclenche un **redémarrage automatique** du Pod correspondant par `kubelet`. Patientez quelques secondes puis vérifiez avec `kubectl get pods -n kube-system` (ou `crictl ps` si l'API Server ne répond plus suite à une erreur de syntaxe).

---

## 3. Comprendre le flux d'une requête API (et le tester)

Toute action dans Kubernetes passe par `kube-apiserver` (port **6443/TCP** par défaut) selon un pipeline strict :



<p align="center">
<img src="../images/api-request-workflow.jpeg" alt="Logo du projet" width="800">
</p>


### Cas pratique : Tester l'accès à l'API Server

1. **Trouver l'endpoint du cluster** :
```bash
kubectl cluster-info

```


2. **Tester un appel anonyme** (doit être refusé en production) :
```bash
curl -k https://<IP-MASTER>:6443/api/v1/namespaces

```


Si `kube-apiserver` est bien configuré (`--anonymous-auth=false`), la requête est immédiatement rejetée (`401 Unauthorized`). Si elle retourne `403 Forbidden`, l'authentification anonyme est encore active.
3. **Vérifier les flags actifs de `kube-apiserver`** :
```bash
ps aux | grep kube-apiserver | tr ' ' '\n' | grep -E "anonymous-auth|authorization-mode|enable-admission-plugins|encryption-provider"

```



---

## 4. Les ports critiques à connaître par cœur

| Nœud | Port | Composant | Risque si exposé |
| --- | --- | --- | --- |
| **Control Plane** | `6443/TCP` | `kube-apiserver` | Accès complet au cluster |
| **Control Plane** | `2379-2380/TCP` | `etcd` | Lecture de **tous** les Secrets et de l'état du cluster |
| **Control Plane** | `10257/TCP` | `kube-controller-manager` | Fuite de métriques / état interne |
| **Control Plane** | `10259/TCP` | `kube-scheduler` | Fuite de métriques / état interne |
| **Tous les nœuds** | `10250/TCP` | `kubelet` API | Exécution de commandes (`exec`) dans les Pods si non authentifié |
| **Worker** | `30000-32767/TCP` | `NodePort` Services | Exposition involontaire d'applications |

### Vérifier les ports ouverts sur un nœud

```bash
sudo ss -ltpn

```

> **Piège CKS** : `netstat` est déprécié et souvent absent des machines d'examen. Utilisez toujours **`ss -ltpn`**.

---

## 5. Guide complet : Auditer son cluster avec `kube-bench`

### C'est quoi `kube-bench` ?

Le **CIS (Center for Internet Security)** publie le *CIS Kubernetes Benchmark*, un référentiel de plus de 200 pages listant les meilleures pratiques de sécurité pour chaque composant Kubernetes (permissions de fichiers, flags d'API Server, configuration `etcd`, `kubelet`, etc.).

**`kube-bench`** (développé par Aqua Security) est un outil open source en Go qui automatise l'exécution de ces centaines de vérifications et vous fournit un rapport précis accompagné des **commandes de remédiation**.

### Comment installer `kube-bench` ?

Vous avez deux façons principales de l'utiliser :

#### Option A : Installer le binaire directement sur le nœud (recommandé pour le lab)

```bash
# Télécharger la dernière version (vérifier les releases GitHub au besoin)
KUBE_BENCH_VERSION="0.8.0"
curl -L "https://github.com/aquasecurity/kube-bench/releases/download/v${KUBE_BENCH_VERSION}/kube-bench_${KUBE_BENCH_VERSION}_linux_amd64.tar.gz" -o kube-bench.tar.gz

tar -xvf kube-bench.tar.gz
sudo mv kube-bench /usr/local/bin/
rm kube-bench.tar.gz

# Vérifier l'installation
kube-bench version

```

#### Option B : L'exécuter sans installation via un Job Kubernetes

Si vous ne voulez pas installer le binaire sur les hôtes, lancez un Job officiel directement dans le cluster :

```bash
# Pour auditer le Control Plane
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml

# Attendre la fin du Job et lire le rapport dans les logs
kubectl logs -l job-name=kube-bench-master

# Pour auditer les Worker Nodes
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-node.yaml
kubectl logs -l job-name=kube-bench-node

```

### Comment utiliser `kube-bench` au quotidien (et à la CKS)

```bash
# Scanner uniquement le Control Plane
kube-bench run --targets master

# Scanner uniquement les nœuds Worker
kube-bench run --targets node

# Scanner une section précise (ex. : API Server = 1.2)
kube-bench run --targets master --check 1.2.1,1.2.6

# Exporter le rapport en JSON dans un fichier
kube-bench run --targets master --json --outputfile report-master.json

# Forcer un profil cloud managé (EKS, GKE, AKS)
kube-bench run --benchmark eks-1.2.0

```

### Comprendre les statuts du rapport

* `[PASS]` : La configuration respecte la recommandation CIS.
* `[FAIL]` : Non-conformité critique détectée (**à corriger en priorité**).
* `[WARN]` : Vérification manuelle nécessaire ou recommandation optionnelle.
* `[INFO]` : Titre de section ou information générale.

### Cas pratique : Corriger une alerte `FAIL` / `WARN`

Imaginons que `kube-bench` remonte :

```text
[FAIL] 1.2.1 Ensure that the --anonymous-auth argument is set to false (Automated)

== Remediations master ==
1.2.1 Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml
on the control plane node and set the below parameter.
--anonymous-auth=false

```

1. **Éditer le manifeste du Static Pod** :
```bash
sudo vim /etc/kubernetes/manifests/kube-apiserver.yaml

```


2. **Ajouter ou modifier le flag** dans `spec.containers[0].command` :
```yaml
- --anonymous-auth=false

```


3. **Sauvegarder et vérifier que le Pod redémarre sainement** :
```bash
kubectl get pods -n kube-system -w

```


4. **Re-tester uniquement le contrôle corrigé** :
```bash
kube-bench run --targets master --check 1.2.1

```


Résultat attendu : `[PASS] 1.2.1 Ensure that the --anonymous-auth argument is set to false`.

---

## 6. Vérifier l'intégrité des binaires Kubernetes (`sha256sum`)

Avant d'installer ou de mettre à jour `kubectl`, `kubeadm` ou `kubelet`, la CKS exige de savoir vérifier que le binaire n'a pas été altéré.

### Cas pratique : Contrôler `kubeadm`

```bash
# 1. Télécharger le binaire et son empreinte officielle
curl -LO "https://dl.k8s.io/v1.30.0/bin/linux/amd64/kubeadm"
curl -LO "https://dl.k8s.io/v1.30.0/bin/linux/amd64/kubeadm.sha256"

# 2. Comparer l'empreinte
echo "$(cat kubeadm.sha256)  kubeadm" | sha256sum --check

```

Résultat attendu :

```text
kubeadm: OK

```

> **Attention** : Tout autre résultat que `OK` (ex. `FAILED`) signifie que le binaire est corrompu ou a été modifié par un tiers : **ne l'exécutez jamais**.

---

## 7. Checklist rapide pour valider ce premier article

* [ ] Je sais initialiser un cluster de lab complet avec `kubeadm` (`containerd` + Calico).
* [ ] Je sais trouver et éditer `/etc/kubernetes/manifests/*.yaml` sans casser `kube-apiserver`.
* [ ] Je sais lister les flags actifs d'un composant avec `ps aux | grep <composant>`.
* [ ] Je connais les ports `6443`, `2379-2380` et `10250` et je sais les vérifier avec `ss -ltpn`.
* [ ] Je sais installer/lancer `kube-bench`, lire un rapport (`PASS`/`FAIL`/`WARN`), appliquer une remédiation et re-vérifier avec `--check`.
* [ ] Je sais vérifier l'intégrité d'un binaire Kubernetes avec `sha256sum --check`.