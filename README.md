# Projet Ynov Amayas - Infrastructure E-Commerce sur AWS EKS

## 📋 Description du Projet

Ce projet implémente une infrastructure complète de déploiement d'une application e-commerce conteneurisée sur AWS utilisant Kubernetes (EKS). Il s'agit d'un projet de fin d'études démontrant la maîtrise de l'Infrastructure as Code (IaC) avec Terraform, l'orchestration de conteneurs avec Kubernetes, et l'intégration de services AWS managés.

L'application déployée est une boutique en ligne complète avec microservices, incluant :
- **Interface utilisateur (UI)** : Frontend de la boutique
- **Service Catalog** : Gestion du catalogue produits
- **Service Cart** : Gestion du panier d'achats
- **Service Checkout** : Processus de validation de commande
- **Service Orders** : Gestion des commandes

## 🏗️ Architecture du Projet

### Structure des Dossiers

```
projet-ynov-amayas/
├── aws/                           # Configuration Terraform et déploiement AWS
│   ├── helm/                      # Charts Helm pour les microservices
│   │   ├── cart/                  # Chart Helm du service panier
│   │   ├── catalog/               # Chart Helm du service catalogue
│   │   ├── checkout/              # Chart Helm du service checkout
│   │   ├── orders/                # Chart Helm du service commandes
│   │   └── ui/                    # Chart Helm de l'interface utilisateur
│   ├── values/                    # Fichiers de valeurs Helm pour chaque service
│   ├── main.tf                    # Configuration Terraform principale
│   ├── kubernetes.tf              # Déploiement des ressources Kubernetes
│   ├── iam.tf                     # Rôles et politiques IAM
│   ├── sg.tf                      # Security Groups AWS
│   ├── opentelemetry.tf           # Configuration OpenTelemetry (observabilité)
│   ├── variables.tf               # Variables Terraform
│   ├── versions.tf                # Versions des providers Terraform
│   ├── data.tf                    # Sources de données Terraform
│   ├── output.tf                  # Outputs Terraform
│   ├── project.json               # Configuration NX pour le monorepo
│   └── Makefile                   # Commandes de déploiement automatisées
│
└── lib/                           # Modules Terraform réutilisables
    ├── images/                    # Module de gestion des images Docker
    │   ├── main.tf
    │   ├── outputs.tf
    │   ├── variables.tf
    │   └── generated.tf.json
    └── tags/                      # Module de gestion des tags AWS
        └── main.tf
```

### Architecture AWS

```
┌──────────────────────────────────────────────────────────────┐
│                         Internet                              │
└────────────────────┬─────────────────────────────────────────┘
                     │
        ┌────────────▼────────────┐
        │    Application Load     │
        │      Balancer (ALB)     │
        └────────────┬────────────┘
                     │
    ┌────────────────▼────────────────┐
    │        Amazon EKS Cluster        │
    │         (Kubernetes 1.30)        │
    │  ┌────────────────────────────┐  │
    │  │     Namespaces:            │  │
    │  │  • ui                      │  │
    │  │  • catalog                 │  │
    │  │  • cart                    │  │
    │  │  • checkout                 │  │
    │  │  • orders                   │  │
    │  └────────────────────────────┘  │
    └──────────────┬──────────────────┘
                   │
    ┌──────────────▼──────────────────┐
    │      Services AWS Managés        │
    ├──────────────────────────────────┤
    │ • RDS (PostgreSQL/MySQL)         │
    │ • DynamoDB                       │
    │ • ElastiCache (Redis)            │
    │ • Amazon MQ (RabbitMQ)           │
    └──────────────────────────────────┘
```

## 🚀 Fonctionnalités Principales

### Infrastructure as Code (Terraform)
- **VPC personnalisé** avec sous-réseaux publics et privés
- **Cluster EKS** avec configuration optimisée pour la production
- **Intégration IAM** avec IRSA (IAM Roles for Service Accounts)
- **Security Groups** granulaires pour chaque microservice
- **Modules réutilisables** pour une architecture maintenable

### Orchestration Kubernetes
- **Déploiements Helm** pour chaque microservice
- **Namespaces isolés** pour la séparation des services
- **Support Istio** (optionnel) pour service mesh
- **Observabilité OpenTelemetry** intégrée
- **Gestion automatisée** des dépendances entre services

### Services AWS Intégrés
- **Amazon RDS** : Bases de données pour les services catalog et orders
- **Amazon DynamoDB** : Stockage NoSQL pour le service cart
- **Amazon ElastiCache** : Cache Redis pour le service checkout
- **Amazon MQ** : Message broker RabbitMQ pour la communication asynchrone
- **VPC CNI** : Réseau natif AWS pour les pods Kubernetes

### Observabilité et Monitoring
- **OpenTelemetry** : Tracing distribué et métriques
- **CloudWatch** : Logs et métriques AWS
- **Support Istio** : Service mesh pour observabilité avancée (optionnel)

## 📦 Prérequis

### Outils Requis
- **Terraform** >= 1.5.0
- **kubectl** >= 1.30
- **Helm** >= 3.0
- **AWS CLI** >= 2.0
- **Make** (pour utiliser le Makefile)
- **jq** (pour le parsing JSON)

### Configuration AWS
- Compte AWS avec permissions administrateur
- Quotas suffisants pour :
  - VPC et sous-réseaux
  - Cluster EKS et nœuds EC2
  - RDS, DynamoDB, ElastiCache
  - Load Balancers

## 🔧 Installation et Déploiement

### 1. Cloner le Repository

```bash
git clone https://github.com/AmayasCockpitio/projet-ynov-amayas.git
cd projet-ynov-amayas/aws
```

### 2. Configuration des Variables

Créer un fichier `terraform.tfvars` :

```hcl
environment_name = "retail-store-prod"
istio_enabled = false
opentelemetry_enabled = true

container_image_overrides = {
  default_repository = "public.ecr.aws/aws-containers"
  default_tag = "latest"
}
```

### 3. Initialisation Terraform

```bash
# Initialiser Terraform
terraform init

# Valider la configuration
terraform validate

# Planifier le déploiement
terraform plan
```

### 4. Déploiement de l'Infrastructure

```bash
# Déployer l'infrastructure complète
terraform apply -auto-approve

# Ou utiliser le Makefile
make deploy
```

### 5. Configuration kubectl

```bash
# Récupérer la configuration kubeconfig
aws eks update-kubeconfig --name retail-store --region eu-west-1

# Vérifier la connexion
kubectl get nodes
kubectl get pods -A
```

## 💻 Utilisation

### Accès à l'Application

Une fois déployée, l'application est accessible via l'ALB :

```bash
# Récupérer l'URL de l'application
kubectl get svc -n ui ui -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

### Vérification des Services

```bash
# Vérifier l'état des pods
kubectl get pods -A

# Vérifier les services
kubectl get svc -A

# Logs d'un service spécifique
kubectl logs -n catalog -l app=catalog
```

### Scaling des Services

```bash
# Scaler un déploiement
kubectl scale deployment -n catalog catalog --replicas=3

# Autoscaling horizontal
kubectl autoscale deployment -n ui ui --min=2 --max=10 --cpu-percent=70
```

## 🧪 Tests

### Tests d'Infrastructure

```bash
# Validation Terraform
terraform validate

# Tests de conformité
terraform plan -detailed-exitcode

# Tests d'intégration (via NX)
npm run test:integration
```

### Tests des Services

```bash
# Test de santé des pods
kubectl get pods -A --field-selector=status.phase!=Running

# Test de connectivité
kubectl run test-pod --image=busybox --rm -it -- wget -O- http://catalog.catalog:8080/health
```

## 📊 Monitoring et Observabilité

### OpenTelemetry

Le projet intègre OpenTelemetry pour :
- **Tracing distribué** : Suivi des requêtes à travers les microservices
- **Métriques** : Performance et utilisation des ressources
- **Logs structurés** : Corrélation avec les traces

### Dashboards CloudWatch

Des métriques sont automatiquement envoyées vers CloudWatch :
- Métriques EKS (CPU, mémoire, réseau)
- Métriques des services AWS (RDS, DynamoDB, ElastiCache)
- Métriques applicatives custom

## 🔐 Sécurité

### Bonnes Pratiques Implémentées

- **IRSA** : IAM Roles for Service Accounts pour l'accès aux services AWS
- **Security Groups** : Isolation réseau entre services
- **Secrets Kubernetes** : Gestion sécurisée des credentials
- **Network Policies** : Contrôle du trafic inter-pods (avec Istio)
- **Encryption** : Chiffrement des données au repos et en transit

### Gestion des Secrets

```bash
# Créer un secret
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='S3cur3P@ss' \
  -n catalog

# Vérifier les secrets
kubectl get secrets -A
```

## 🚦 CI/CD et Automatisation

### Pipeline de Déploiement

Le projet utilise NX pour la gestion du monorepo :

```bash
# Build
npm run build

# Tests
npm run test

# Lint
npm run lint

# Déploiement
npm run deploy
```

### GitOps Ready

La structure supporte une approche GitOps avec :
- Charts Helm versionnés
- Configuration déclarative
- Séparation environnements (dev/staging/prod)

## 🛠️ Maintenance et Dépannage

### Commandes Utiles

```bash
# Voir les logs d'un pod
kubectl logs -f -n <namespace> <pod-name>

# Débugger un pod
kubectl exec -it -n <namespace> <pod-name> -- /bin/bash

# Décrire une ressource
kubectl describe pod -n <namespace> <pod-name>

# Rollback d'un déploiement
kubectl rollout undo deployment -n <namespace> <deployment-name>
```

### Problèmes Courants

**Pods en CrashLoopBackOff**
```bash
# Vérifier les logs
kubectl logs -n <namespace> <pod-name> --previous

# Vérifier les events
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
```

**Problèmes de connectivité**
```bash
# Tester la résolution DNS
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup catalog.catalog

# Vérifier les endpoints
kubectl get endpoints -n <namespace>
```

## 📈 Optimisation et Performance

### Recommandations

1. **Ressources** : Ajuster les requests/limits selon l'usage réel
2. **HPA** : Configurer l'autoscaling horizontal pour tous les services
3. **Cache** : Optimiser l'utilisation d'ElastiCache
4. **Database** : Tuning des paramètres RDS pour la performance

### Monitoring des Coûts

```bash
# Estimer les coûts Terraform
terraform plan -out=plan.tfplan
terraform show -json plan.tfplan | jq '.resource_changes[] | select(.change.actions[] == "create")'
```

## 🤝 Contribution

Pour contribuer au projet :

1. Fork le repository
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📚 Documentation Additionnelle

### Ressources Externes
- [Documentation AWS EKS](https://docs.aws.amazon.com/eks/)
- [Documentation Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest)
- [Helm Charts Best Practices](https://helm.sh/docs/chart_best_practices/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

### Structure des Modules Terraform

Chaque module dans `/lib` est conçu pour être réutilisable :
- **Module images** : Gestion centralisée des images Docker
- **Module tags** : Standardisation des tags AWS pour la gouvernance
- **Module vpc** : Création du réseau (importé depuis des modules externes)
- **Module eks** : Configuration du cluster Kubernetes (importé)
- **Module dependencies** : Gestion des services AWS managés (importé)

## 👥 Équipe et Crédits

- **Développeur Principal** : Amayas - [@AmayasCockpitio](https://github.com/AmayasCockpitio)
- **Formation** : Ynov Campus
- **Projet** : Projet de fin d'études - Infrastructure Cloud & DevOps

## 📄 License

Ce projet est à des fins éducatives dans le cadre de la formation Ynov.

## 🎯 Roadmap

### Améliorations Futures
- [ ] Migration vers Kubernetes 1.31
- [ ] Intégration complète d'Istio Service Mesh
- [ ] Ajout de Prometheus et Grafana pour le monitoring
- [ ] Implementation de Flux CD pour GitOps
- [ ] Support multi-régions avec Global Accelerator
- [ ] Backup automatisé avec Velero
- [ ] Politique de sécurité avec OPA (Open Policy Agent)

---

**Note** : Ce projet démontre l'implémentation d'une infrastructure cloud moderne utilisant les meilleures pratiques DevOps et Cloud Native. Il combine Infrastructure as Code, orchestration de conteneurs, et services managés AWS pour créer une solution e-commerce scalable et résiliente.
