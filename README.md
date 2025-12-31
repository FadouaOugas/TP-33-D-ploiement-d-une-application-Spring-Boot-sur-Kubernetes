# Cloud Microservice Platform

Application Spring Boot professionnelle démontrant le déploiement sur Kubernetes avec intégration ConfigMap, configuration de sécurité et APIs RESTful.

## Description

Ce projet est une application cloud-native refactorisée et personnalisée, conçue pour démontrer les meilleures pratiques de déploiement d'applications Spring Boot sur Kubernetes. L'application intègre la configuration externalisée via ConfigMap, la sécurité avec Spring Security, et expose des APIs RESTful.

## Technologies

- Spring Boot 3.2.0
- Java 17
- Kubernetes
- Docker
- MySQL
- Spring Security
- Spring Data JPA
- Maven

## Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur
- Docker
- Kubernetes (minikube, k3s, ou cluster cloud)
- kubectl

## Installation

### 1. Compiler le projet

```bash
mvn clean package
```

### 2. Construire l'image Docker

```bash
docker build -t cloud-microservice-platform:2.0.0 .
```

## Utilisation

### Déploiement Local (Docker Compose)

```bash
docker-compose up -d
```

L'application sera accessible à l'adresse : `http://localhost:8081`

### Déploiement Kubernetes

#### 1. Créer le Namespace

```bash
kubectl apply -f k8s-namespace.yaml
```

#### 2. Créer le ConfigMap

```bash
kubectl apply -f k8s-configmap.yaml
```

#### 3. Déployer l'Application

```bash
kubectl apply -f k8s-deployment.yaml
```

#### 4. Créer le Service

```bash
kubectl apply -f k8s-service.yaml
```

#### 5. Vérifier le Déploiement

```bash
kubectl get pods -n cloud-platform
kubectl get services -n cloud-platform
kubectl logs -f <pod-name> -n cloud-platform
```

## Configuration

### ConfigMap

Le ConfigMap `k8s-configmap.yaml` contient :
- Message d'accueil personnalisé
- Variables d'environnement
- Configuration applicative

### Variables d'Environnement

- `APP_MESSAGE` - Message d'accueil
- `SPRING_PROFILES_ACTIVE` - Profil actif (dev/prod)

## Endpoints API

### Health Check

```bash
GET /actuator/health
```

### API Principale

```bash
GET /api/hello
GET /api/greet
```

## Sécurité

L'application inclut Spring Security avec :
- Configuration de base
- Authentification
- Autorisation
- Support CORS

## Scaling

Pour scaler l'application :

```bash
kubectl scale deployment cloud-platform-deployment --replicas=3 -n cloud-platform
```

## Monitoring

Vérifier les logs :

```bash
kubectl logs -f deployment/cloud-platform-deployment -n cloud-platform
```

## Nettoyage

Supprimer le déploiement :

```bash
kubectl delete -f k8s-service.yaml
kubectl delete -f k8s-deployment.yaml
kubectl delete -f k8s-configmap.yaml
kubectl delete -f k8s-namespace.yaml
```

Ou utiliser le script de nettoyage :

```bash
./cleanup.sh
```

## Structure des Manifestes Kubernetes

- `k8s-namespace.yaml` - Namespace Kubernetes
- `k8s-configmap.yaml` - Configuration applicative
- `k8s-deployment.yaml` - Déploiement de l'application
- `k8s-service.yaml` - Exposition du service

## Auteur

**Fadoua Ougas**
