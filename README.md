# postgres-k8s-setup

Ce projet déploie une base PostgreSQL minimale dans un namespace Kubernetes local.

> Destiné au développement local uniquement : mot de passe en clair dans le manifeste et `fsync=off` (rapide en écriture, mais perte de données possible en cas d'arrêt brutal de la machine).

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

Vous devriez voir un pod PostgreSQL en cours d’exécution, et le service avec une `EXTERNAL-IP` assignée.

## Accéder à PostgreSQL depuis DBeaver

Le service est de type `LoadBalancer` : Rancher Desktop expose directement le port 5555 sur `localhost`, aucun port-forward n'est nécessaire.

Configurez DBeaver avec :
- Host: `localhost`
- Port: `5555`
- Database: `test`
- Username: `admin`
- Password: `admin`

Depuis un autre pod du cluster : `postgres-service.database.svc.cluster.local:5555`.

## Vérifier les variables définies dans le secret

```bash
kubectl get secret pg-secret -n database -o yaml
```

## Supprimer le déploiement

Les deux commandes suivantes suppriment aussi le PVC, donc les données.

```bash
kubectl delete namespace database
```

Ou si vous voulez seulement supprimer les objets du namespace :

```bash
kubectl delete -f postgres-minimal.yaml
```
