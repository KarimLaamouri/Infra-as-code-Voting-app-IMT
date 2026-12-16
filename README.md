# Voting app : Docker, Kubernetes, hybride K8s + Ansible

Sujet du cours : dépôt `upstream` (gitlab.imt-atlantique.fr/login-nuage/project).

| Version | Dossier | Où tourne PostgreSQL |
|---|---|---|
| 1. Docker Compose | racine | conteneur |
| 2. Kubernetes (GKE) | `k8s/` | pod + PVC |
| 3. Hybride | `hybrid/` | VM GCE configurée par Ansible |

---

## 1. Docker Compose

```bash
docker compose up -d --build
```

- Vote : http://localhost:8000 (nginx → 2 réplicas de `vote`)
- Résultats : http://localhost:4000
- `seed` envoie les votes de test au démarrage puis s'arrête.

Arrêt : `docker compose down` (ajouter `-v` pour supprimer aussi le volume de la base).

---

## 2. Kubernetes (GKE)

Prérequis : `gcloud`, `kubectl`, `gke-gcloud-auth-plugin`. Images dans Artifact Registry
(`europe-west3-docker.pkg.dev/<PROJECT_ID>/voting-image/*`), lisibles par le compte de service des nœuds.

```bash
gcloud container clusters create voting-cluster --zone europe-west3-a \
  --num-nodes 1 --machine-type e2-standard-2

kubectl apply -f k8s/redis.yaml -f k8s/db.yaml -f k8s/worker.yaml -f k8s/vote.yaml -f k8s/result.yaml
kubectl rollout status deployment/vote
kubectl apply -f k8s/seed.yaml
kubectl get svc vote result        # EXTERNAL-IP des deux LoadBalancer
```

- Vote : `http://<EXTERNAL-IP vote>:5000` (Service exposé sur 5000, le port que `seed` utilise)
- Résultats : `http://<EXTERNAL-IP result>`
- Le Job `seed` est lancé après `vote` pour ne pas perdre de votes. Il ne redémarre pas. Pour le relancer :
  `kubectl delete job seed && kubectl apply -f k8s/seed.yaml`.

Nettoyage :
```bash
kubectl delete -f k8s/
gcloud container clusters delete voting-cluster --zone europe-west3-a
```

---

## 3. Hybride : application sur GKE, PostgreSQL sur une VM (Ansible)

Prérequis : une VM Ubuntu 24.04 dans le même VPC que le cluster, un accès SSH pour Ansible,
une règle de pare-feu `tcp:5432` depuis la plage des pods (`10.0.0.0/8`), Ansible avec les collections
`community.postgresql` et `ansible.posix`.

### 3.1 Configurer la base (depuis `hybrid/ansible/`)

1. Mettre l'IP publique de la VM dans `inventories/inventory.ini`.
2. Lancer :
```bash
ansible-playbook playbooks/site.yml
```
Le rôle `postgresql` installe PostgreSQL, crée la base `voting_db` et l'utilisateur `db_user`, ouvre
`pg_hba.conf` et `listen_addresses`. Il règle aussi `vm.vfs_cache_pressure=90` et `shared_buffers`
(25 % de la RAM, calculé à partir des facts).
Le mot de passe est dans `inventories/group_vars/all/vault.yml`.

Sauvegarde (le dump est copié dans `hybrid/ansible/backups/`) :
```bash
ansible-playbook playbooks/backup.yml
```

### 3.2 Déployer l'application (depuis la racine)

1. Mettre l'IP **interne** de la VM dans l'EndpointSlice de `hybrid/k8s/db.yaml`. Le Service `db`
   n'a pas de selector : il pointe vers la VM.
2. Lancer :
```bash
kubectl apply -f hybrid/k8s/db-secret.yaml -f hybrid/k8s/db.yaml -f hybrid/k8s/redis.yaml \
  -f hybrid/k8s/worker.yaml -f hybrid/k8s/vote.yaml -f hybrid/k8s/result.yaml
kubectl rollout status deployment/vote
kubectl apply -f hybrid/k8s/seed.yaml
```

`result` et `worker` utilisent les images `:hybrid`, qui lisent `POSTGRES_HOST`, `POSTGRES_USERNAME`,
`POSTGRES_PASSWORD` (Secret `db-credentials`) et `POSTGRES_DB`.

Vérifier les votes directement sur la VM :
```bash
sudo -u postgres psql -d voting_db -c "SELECT vote, COUNT(*) FROM votes GROUP BY vote;"
```

Nettoyage : `kubectl delete -f hybrid/k8s/`, supprimer le cluster, arrêter la VM.
