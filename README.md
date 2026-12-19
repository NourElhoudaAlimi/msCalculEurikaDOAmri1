# msCalculEurika : application de calcul en microservices

![CI](https://github.com/NourElhoudaAlimi/msCalculEurikaDOAmri1/actions/workflows/ci.yml/badge.svg)

Application de calcul reposant sur une architecture **microservices** : découverte de services avec **Eureka**, point d'entrée unique avec **Spring Cloud Gateway**, persistance **MySQL**, supervision avec **Prometheus** et **Grafana**, et déploiement avec **Docker Compose**. Un pipeline **GitHub Actions** compile, construit et teste l'ensemble à chaque push.

## Sommaire

1. [Architecture](#architecture)
2. [Technologies](#technologies)
3. [Structure du projet](#structure-du-projet)
4. [Prérequis](#prérequis)
5. [Démarrage rapide avec Docker](#démarrage-rapide-avec-docker)
6. [Lancement sans Docker](#lancement-sans-docker)
7. [API et URLs de test](#api-et-urls-de-test)
8. [Supervision](#supervision)
9. [Pipeline CI/CD](#pipeline-cicd)
10. [Dépannage](#dépannage)
11. [Auteur](#auteur)

## Architecture

```mermaid
flowchart LR
    Client([Client]) --> GW[Gateway-Service :8181]
    GW --> STAT[CalculStatistique-Service :8083]
    GW --> CALC[Calculatrice-Service :8084]
    STAT -- Feign --> CALC
    CALC --> DB[(MySQL calculdb1)]
    GW -. enregistrement .-> EUR[Eureka-Service :8761]
    STAT -. enregistrement .-> EUR
    CALC -. enregistrement .-> EUR
    PROM[Prometheus] --> CALC
    PROM --> STAT
    GRAF[Grafana] --> PROM
```

| Service | Port | Rôle |
|---|---|---|
| Eureka-Service | 8761 | Annuaire : chaque service s'y enregistre et s'y fait retrouver par son nom |
| Caculatrice-Service | 8084 | Effectue les calculs et les enregistre dans MySQL |
| CalculStatistique-Service | 8083 | Calcule des statistiques en appelant la Calculatrice via Feign |
| Gateway-Service | 8181 | Point d'entrée unique, routes créées automatiquement depuis Eureka |
| MySQL | 3307 (hôte) | Base `calculdb1`, table `resultat` |
| Prometheus | 9091 (hôte) | Collecte des métriques |
| Grafana | 3000 | Tableaux de bord |

## Technologies

- Java 17, Spring Boot 3.5, Spring Cloud (Eureka, Gateway, OpenFeign)
- Spring Data JPA / Hibernate, MySQL 8
- Maven
- Docker et Docker Compose
- GitHub Actions
- Prometheus et Grafana

## Structure du projet

```
msCalculEurikaDOAmri1/
├── Eureka-Service/              # serveur de découverte
├── Caculatrice-Service/         # calculs + persistance MySQL
├── CalculStatistique-Service/   # statistiques (client Feign)
├── Gateway-Service/             # passerelle d'entrée
├── docker-compose.yml           # orchestration de tous les conteneurs
├── prometheus.yml               # configuration de Prometheus
├── .github/workflows/ci.yml     # pipeline CI
├── pom.xml
└── README.md
```

Chaque service contient son `pom.xml`, son `Dockerfile` et son dossier `src`.

## Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Git
- Pour un lancement sans Docker : JDK 17, Maven 3.9+ et MySQL 8

## Démarrage rapide avec Docker

### 1. Cloner le dépôt

```bash
git clone https://github.com/NourElhoudaAlimi/msCalculEurikaDOAmri1.git
cd NOM-DU-DEPOT
```

### 2. Lancer les conteneurs

Le fichier `docker-compose.yml` utilise les images publiées sur Docker Hub (`nouralimi/...`) :

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Le démarrage complet prend 30 à 60 secondes : la Calculatrice attend que MySQL soit en bonne santé (`healthy`).

### 3. Reconstruire les images localement (facultatif)

Les Dockerfile copient le JAR compilé du dossier `target`. Il faut donc le générer avant :

```bash
for s in Eureka-Service Caculatrice-Service CalculStatistique-Service Gateway-Service; do
  (cd $s && mvn clean package -DskipTests)
done
docker build -t nouralimi/eureka-service ./Eureka-Service
docker build -t nouralimi/calculatrice-service ./Caculatrice-Service
docker build -t nouralimi/calculstatistique-service ./CalculStatistique-Service
docker build -t nouralimi/gateway-service ./Gateway-Service
```

Sous PowerShell, lance la commande `mvn clean package -DskipTests` dans chaque dossier de service, puis les quatre `docker build`.

### 4. Arrêter

```bash
docker compose down        # arrête et supprime les conteneurs
docker compose down -v     # supprime aussi les volumes (données MySQL et Grafana)
```

## Lancement sans Docker

Démarre MySQL (base `calculdb1`, utilisateur `root`), puis lance chaque service dans un terminal, **dans cet ordre** :

```bash
cd Eureka-Service && mvn spring-boot:run
cd Caculatrice-Service && mvn spring-boot:run
cd CalculStatistique-Service && mvn spring-boot:run
cd Gateway-Service && mvn spring-boot:run
```

Vérifie ensuite http://localhost:8761 : les trois services doivent apparaître avec le statut **UP**.

## API et URLs de test

Les services sont des API REST : la racine `/` n'affiche aucune page, il faut appeler une route précise.

### Directement sur les services

| Description | URL |
|---|---|
| Dashboard Eureka | http://localhost:8761 |
| Test de la Calculatrice | http://localhost:8084/api/calcul/test |
| Liste des résultats enregistrés | http://localhost:8084/api/calcul/resultats |
| Somme de a et b | http://localhost:8084/api/calcul/somme?a=10&b=20 |
| Moyenne de a et b | http://localhost:8083/api/stats/moyenne?a=10&b=20 |
| Santé de CalculStatistique | http://localhost:8083/actuator/health |

### Via la Gateway

La Gateway utilise la découverte automatique : le nom du service, **en minuscules**, précède la route.

```
http://localhost:8181/<nom-du-service>/<route>
```

| Description | URL |
|---|---|
| Résultats | http://localhost:8181/calculatrice-service/api/calcul/resultats |
| Somme | http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20 |
| Moyenne | http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=10&b=20 |

Résultats attendus : la somme de 10 et 20 donne `30.0`, et la moyenne donne `15.0`.

### Voir les données dans MySQL

```bash
docker exec -it mysql mysql -uroot -proot -e "USE calculdb1; SELECT * FROM resultat;"
```

## Supervision

| Outil | URL | Identifiants |
|---|---|---|
| Prometheus | http://localhost:9091 | aucun |
| Grafana | http://localhost:3000 | `admin` / `admin` (à changer à la première connexion) |

Prometheus lit sa configuration dans `prometheus.yml`, à la racine du projet. Exemple :

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: calculatrice
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["calculatrice-service:8084"]

  - job_name: calculstatistique
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["calculstatistique-service:8083"]
```

Chaque service doit exposer ses métriques : dépendances `spring-boot-starter-actuator` et `micrometer-registry-prometheus` dans le `pom.xml`, et dans `application.properties` :

```properties
management.endpoints.web.exposure.include=health,info,prometheus
```

Dans Grafana, ajoute la source de données **Prometheus** avec l'URL `http://prometheus:9090` (le nom du conteneur et son port interne, pas 9091), puis importe un tableau de bord (par exemple l'ID 4701, « JVM Micrometer »).

## Pipeline CI/CD

Le workflow `.github/workflows/ci.yml` se déclenche à chaque `push` et `pull_request` sur `main`. Il effectue :

1. Récupération du code
2. Installation de Java 17
3. Compilation des 4 JARs avec Maven
4. Construction des images Docker
5. Démarrage des conteneurs et attente
6. Tests HTTP de Eureka et de la route `moyenne`
7. Affichage des logs
8. Arrêt des conteneurs

Le résultat s'affiche dans l'onglet **Actions** du dépôt. Pour publier aussi les images sur Docker Hub, ajoute les secrets `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN` dans **Settings, Secrets and variables, Actions**.

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Could not resolve host: github.com` | DNS ou connexion | Vérifier le réseau, changer le DNS |
| `MalformedInputException` au build | Fichier `application.properties` non UTF-8 | Réenregistrer le fichier en UTF-8 |
| `Connection refused` vers MySQL | MySQL non démarré | `docker compose ps`, attendre le statut `healthy` |
| `Failed to determine suitable jdbc url` | Ligne `spring.datasource.url` absente ou mal lue | Vérifier le fichier, puis `mvn clean` |
| `port is already allocated` | Port déjà occupé (XAMPP, ancien service) | Arrêter le programme concerné |
| Whitelabel Error Page à la racine | Normal pour une API | Appeler une route précise |
| Whitelabel Error Page via la Gateway | Nom du service oublié dans l'URL | Utiliser `/<nom-du-service>/...` |
| `400 Bad Request` sur `/moyenne` | Paramètres `a` et `b` manquants | Ajouter `?a=10&b=20` |
| `COPY failed: no source files` | Dossier `target` vide | Lancer `mvn clean package -DskipTests` |
| `docker compose` : conteneur Prometheus en erreur | `prometheus.yml` absent | Créer le fichier à la racine du projet |

Pour lire les logs d'un conteneur :

```bash
docker compose logs -f calculatrice-service
```

## Auteur

Projet réalisé dans le cadre du Master 1 (FSS) par **nouralimi**.
