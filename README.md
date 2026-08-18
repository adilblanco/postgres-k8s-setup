# postgres-k8s-setup

Ce projet déploie une base PostgreSQL minimale dans un namespace Kubernetes local.

## Prérequis

- Rancher Desktop ou un cluster Kubernetes local fonctionnel
- `kubectl` installé et configuré
- `KUBECONFIG` pointé vers votre cluster local

## Déployer le cluster PostgreSQL

Depuis le dossier du projet :

```bash
kubectl apply -f postgres-minimal.yaml
```

Cela crée le namespace `database` ainsi que les ressources suivantes :
- Namespace : `database`
- Secret : `pg-secret`
- PVC : `pg-pvc`
- Deployment : `postgres-deploy`
- Service : `postgres-service`

## Vérifier le déploiement

```bash
kubectl get ns
kubectl get pods -n database
kubectl get svc -n database
```

Vous devriez voir un pod PostgreSQL en cours d’exécution.

## Accéder à PostgreSQL depuis DBeaver

Le service est exposé en interne dans le cluster, donc il faut faire un port-forward depuis votre machine locale :

```bash
kubectl port-forward -n database svc/postgres-service 5555:5555
```

Laissez cette commande ouverte dans un terminal, puis configurez DBeaver avec :
- Host: `localhost`
- Port: `5555`
- Database: `test`
- Username: `admin`
- Password: `admin`

## Vérifier les variables définies dans le secret

```bash
kubectl get secret pg-secret -n database -o yaml
```

## Supprimer le déploiement

```bash
kubectl delete namespace database
```

Ou si vous voulez seulement supprimer les objets du namespace :

```bash
kubectl delete -f postgres-minimal.yaml
```
