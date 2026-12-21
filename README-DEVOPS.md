# Projet DevOps - Gestion des projets

**Étudiante :** Sarah Jardak
**Classe :** 4Fintech3

## Objectif

Mise en place d'une chaîne DevOps automatisée pour une
application de gestion des projets basée sur Spring Boot,
Angular et MySQL.

## Technologies

- Spring Boot et Java 17
- Angular et Nginx
- MySQL 8
- Git et GitHub
- Maven
- Jenkins
- SonarQube
- Docker et Docker Compose
- Prometheus et Grafana

## Architecture CI/CD

GitHub -> Jenkins -> Maven -> SonarQube -> Quality Gate
-> Docker Build -> Docker Compose -> Déploiement

Le monitoring est assuré par Spring Boot Actuator,
Prometheus et Grafana.

## Configuration initiale

Créer un fichier .env à la racine du projet avec :

```env
MYSQL_PASSWORD=VOTRE_MOT_DE_PASSE
MYSQL_ROOT_PASSWORD=VOTRE_MOT_DE_PASSE_ROOT
```

Ne jamais publier ce fichier sur GitHub.
Pour une base existante, conserver ses identifiants.

## Compilation et tests

```bash
mvn -B -f backend/pom.xml clean verify
```

## Déploiement Docker

```bash
docker compose -p devops-appgestiondesprojets up -d --build
```

Image Docker du backend :

jardaksarah_4fintech3_gestiondesprojets:1.0.0

## Configuration Jenkins

Installer le plugin SonarQube Scanner.

Configurer un serveur SonarQube nommé SonarQube.

Créer les identifiants Jenkins de type Secret text :

- sonarqube-token
- mysql-password
- mysql-root-password

Créer un projet de type Pipeline et utiliser le Jenkinsfile
fourni dans le dépôt.

Jenkins doit disposer des permissions Docker nécessaires.

Le pipeline automatise la récupération du code,
la compilation, les tests, l'analyse SonarQube et le
déploiement du backend et du frontend.

Le déploiement est bloqué si le Quality Gate échoue.
Le conteneur MySQL existant est conservé.

## Continuous Monitoring

Les fichiers de configuration se trouvent dans monitoring/.

Choisir un mot de passe Grafana :

```bash
read -rsp "Mot de passe Grafana : " GRAFANA_ADMIN_PASSWORD
echo
export GRAFANA_ADMIN_PASSWORD
```

Démarrer Prometheus et Grafana après l'application :

```bash
docker compose -p devops-monitoring \
  -f monitoring/docker-compose.yml up -d
```

Importer le fichier monitoring/grafana/dashboard.json
dans Grafana et sélectionner la source Prometheus.

## Services et ports

| Service | Port |
|---|---|
| Frontend Angular | 4200 |
| Backend Spring Boot | 8083 |
| Jenkins | 8080 |
| SonarQube | 9000 |
| Grafana | 3000 |
| Prometheus (accès local) | 9090 |
| Actuator (réseau Docker interne) | 8081 |
| MySQL (réseau Docker interne) | 3306 |

## Vérification de l'application

```bash
curl -i http://localhost:4200/api/entreprise/all
```

Résultat attendu : HTTP 200 et une réponse JSON.

## Indicateurs de monitoring

- Disponibilité du backend
- Uptime
- Utilisation CPU
- Mémoire JVM
- Nombre de requêtes HTTP
- Temps de réponse moyen

## Limites et améliorations

Le projet utilise un environnement local de TP.
Les anomalies de sécurité détectées par SonarQube
restent à examiner et la couverture JaCoCo reste à configurer.

Kubernetes constitue une amélioration future optionnelle.
