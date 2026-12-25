# Architecture Kubernetes & Fonctionnement du CNI — Rapport de Révision CKS

Ce document synthétise les points essentiels abordés aujourd'hui sur l'architecture interne d'un cluster Kubernetes (**Control Plane** vs **Worker Node**), la présence de `kube-proxy` sur le nœud maître, et le fonctionnement bas niveau des plugins **CNI (*Container Network Interface*)** avec des commandes de vérification concrètes pour la préparation à la certification **CKS**.

---

## Table des matières

1. [Architecture d'un cluster : Control Plane vs Worker Node](#1-architecture-dun-cluster--control-plane-vs-worker-node)
2. [Le nœud Control-Plane exécute-t-il `kube-proxy` ?](#2-le-nœud-control-plane-exécute-t-il-kube-proxy-)
3. [Comprendre les plugins CNI sous le capot](#3-comprendre-les-plugins-cni-sous-le-capot)
4. [Vérifications pratiques sur un nœud de lab (CKS)](#4-vérifications-pratiques-sur-un-nœud-de-lab-cks)

---

## 1. Architecture d'un cluster : Control Plane vs Worker Node

Un cluster Kubernetes est composé de deux types de nœuds qui travaillent ensemble : le **Control Plane** (qui prend les décisions) et les **Worker Nodes** (qui exécutent les applications).

### Composants d'un Control-Plane Node (le « cerveau »)

Le Control Plane gère l'état global du cluster, l'authentification et l'ordonnancement des Pods :

* **`kube-apiserver`** : Porte d'entrée unique du cluster. Il expose l'API REST Kubernetes, authentifie et autorise les requêtes, applique les *admission controllers*, et est le **seul composant autorisé à communiquer avec `etcd`**.
* **`etcd`** : Base de données clé-valeur distribuée qui stocke l'ensemble de l'état, de la configuration et des **Secrets** du cluster.
* **`kube-scheduler`** : Surveille les nouveaux Pods qui ne sont pas encore assignés à un nœud et choisit le Worker Node le plus adapté (selon les ressources disponibles, les règles d'affinité, les *taints/tolerations*, etc.).
* **`kube-controller-manager`** : Exécute les boucles de contrôle (*controllers*) qui comparent l'état actuel du cluster à l'état désiré (ex. : *Node Controller*, *Replication Controller*, *Endpoints Controller*, *Service Account & Token Controller*).
* **`cloud-controller-manager`** *(optionnel)* : Fait le lien entre le cluster et l'API d'un fournisseur cloud (AWS, GCP, Azure) pour gérer les *LoadBalancers*, les routes réseau ou les volumes managés.

### Composants d'un Worker Node (les « muscles »)

Les Worker Nodes hébergent et font tourner les applications conteneurisées (les Pods) :

* **`kubelet`** : Agent principal présent sur chaque nœud. Il reçoit les spécifications des Pods (`PodSpecs`) depuis `kube-apiserver` et s'assure que les conteneurs définis sont démarrés et en bonne santé.
* **`kube-proxy`** : Maintient les règles réseau (via `iptables` ou `IPVS`) sur le nœud pour assurer le routage et la répartition de charge (*load balancing*) entre les Services Kubernetes et les Pods.
* **Container Runtime (via CRI — *Container Runtime Interface*)** : Moteur chargé de télécharger les images et de lancer/arrêter réellement les conteneurs (par défaut `containerd` ou `CRI-O`).
* **Plugins CNI (*Container Network Interface*)** : Gèrent l'allocation des adresses IP aux Pods et leur connectivité réseau entre les nœuds (ex. : Calico, Cilium, Flannel).
* **Drivers CSI (*Container Storage Interface*)** *(si stockage persistant)* : Permettent de monter des volumes de stockage externes (disques cloud, NFS, stockage bloc) dans les Pods.

> **À retenir pour la CKS :** La compromission d'un **Worker Node** expose les Pods qui y tournent (un risque contenu), tandis que la compromission de **`kube-apiserver`** ou d'**`etcd`** sur le Control Plane signifie la **prise de contrôle totale du cluster**.

---

## 2. Le nœud Control-Plane exécute-t-il `kube-proxy` ?

**Oui.** Sur un cluster déployé avec `kubeadm` (et dans la majorité des configurations standards), le nœud `control-plane` exécute aussi **`kube-proxy`** (ainsi que `kubelet`).

* **Pourquoi ?** `kube-proxy` est déployé sous forme de **`DaemonSet`**, ce qui signifie qu'il tourne sur **tous les nœuds** du cluster (`control-plane` inclus) pour assurer le routage des Services Kubernetes sur l'ensemble des machines.
* **Exceptions :**
  * Utilisation d'une solution CNI comme **Cilium** configurée en mode remplacement de `kube-proxy`.
  * Control-plane totalement managé (ex. : **EKS**, **GKE**), où vous n'y avez pas accès.

---

## 3. Comprendre les plugins CNI sous le capot

*Référence : **Learning Kubernetes Security** (Raul Lapaz, Chapitre 1, page 12).*

### A. *« The CNI plugin must be installed within the system. »*

Kubernetes ne sait pas faire de réseau tout seul : lorsqu'un cluster est installé avec `kubeadm`, les nœuds restent en état **`NotReady`** tant qu'aucun plugin CNI (Calico, Cilium, Flannel...) n'est installé.

Sur chaque nœud Linux (**Worker** et **Control Plane**), un plugin CNI se traduit par des fichiers présents sur le disque dur de la machine, à deux endroits standards :

| Emplacement sur l'hôte | Contenu | Exemples |
| :--- | :--- | :--- |
| **`/opt/cni/bin/`** | Programmes (binaires exécutables) | `calico`, `calico-ipam`, `bridge`, `loopback`, `portmap` |
| **`/etc/cni/net.d/`** | Fichiers de configuration réseau | `10-calico.conflist` |

Même lorsque vous installez Calico ou Cilium via un `kubectl apply` (qui déploie un `DaemonSet`), le rôle de ce Pod d'installation est justement de **copier ces fichiers exécutables et de configuration sur le système de fichiers de l'hôte**.

### B. *« The CNI plugin is implemented as an executable, and the container runtime interacts with it using JSON payloads. »*

Un plugin CNI n'est pas forcément un serveur qui tourne en permanence en arrière-plan comme un démon web. Au sens de la spécification CNI, c'est un **programme binaire (exécutable Linux)** que le *container runtime* (`containerd`, `CRI-O`) appelle ponctuellement à la demande.

#### Scénario exact au démarrage d'un Pod

1. `kubelet` demande à `containerd` de créer le Pod (et son espace réseau isolé / *network namespace*).
2. `containerd` lit le fichier de configuration JSON présent dans `/etc/cni/net.d/`.
3. `containerd` exécute le binaire du plugin CNI (dans `/opt/cni/bin/`) en lui passant :
   * Des **variables d'environnement** (ex. `CNI_COMMAND=ADD`, `CNI_NETNS=/var/run/netns/...`).
   * Un **payload JSON** sur l'entrée standard (`stdin`) décrivant la configuration réseau souhaitée (nom du réseau, plage d'IP / IPAM, capacités comme `portMappings`).
4. Le binaire CNI configure l'interface réseau virtuelle (`veth`), attribue une IP au Pod, puis renvoie un résultat en **JSON** sur la sortie standard (`stdout`) pour confirmer à `containerd` que le Pod est bien connecté au réseau.

Lorsque le Pod est supprimé, `containerd` rappelle exactement le même exécutable avec **`CNI_COMMAND=DEL`** et un payload JSON pour nettoyer l'interface et libérer l'adresse IP.

---

## 4. Vérifications pratiques sur un nœud de lab (CKS)

Pour observer concrètement les binaires et la configuration JSON du CNI sur votre cluster :

```bash
# Voir les exécutables CNI installés sur le système
ls -la /opt/cni/bin/

# Voir la configuration JSON lue par containerd
ls -la /etc/cni/net.d/
cat /etc/cni/net.d/*
```