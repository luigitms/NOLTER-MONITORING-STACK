# Nolter Monitoring Stack

Stack de supervision Docker pensée pour les indépendants, TPE et PME.

Ce projet permet de déployer rapidement une base de supervision avec **Prometheus**, **Grafana**, **Alertmanager**, **Node Exporter**, **cAdvisor**, **Blackbox Exporter** et un service web de démonstration basé sur **Nginx**.

L’objectif est de proposer une stack simple, compréhensible et réutilisable pour superviser un petit serveur, des conteneurs Docker et la disponibilité de services web.

---

## Objectifs du projet

Cette stack permet de :

- superviser un serveur Linux ;
- surveiller l’utilisation CPU, RAM et disque ;
- superviser des conteneurs Docker ;
- vérifier la disponibilité de sites web ou services HTTP/HTTPS ;
- centraliser les métriques dans Prometheus ;
- visualiser les données dans Grafana ;
- tester une panne volontaire avec un service web de démonstration ;
- préparer une base d’alerting avec Alertmanager.

---

## Stack utilisée

| Outil | Rôle |
|---|---|
| Prometheus | Collecte et stockage des métriques |
| Grafana | Tableaux de bord et visualisation |
| Node Exporter | Métriques système Linux |
| cAdvisor | Métriques des conteneurs Docker |
| Blackbox Exporter | Tests HTTP/HTTPS de disponibilité |
| Alertmanager | Gestion des alertes Prometheus |
| Nginx Demo Web | Service web de test supervisé par Blackbox Exporter |

---

## Architecture

```text
Serveur Docker
├── Prometheus
│   ├── Scrape Prometheus
│   ├── Scrape Node Exporter
│   ├── Scrape cAdvisor
│   ├── Scrape Blackbox Exporter
│   └── Envoie les alertes vers Alertmanager
│
├── Grafana
│   ├── Datasource Prometheus provisionnée automatiquement
│   └── Dashboard Nolter System Overview provisionné automatiquement
│
├── Node Exporter
│   └── Expose les métriques système Linux
│
├── cAdvisor
│   └── Expose les métriques Docker
│
├── Blackbox Exporter
│   └── Teste la disponibilité HTTP/HTTPS
│
├── Alertmanager
│   └── Centralise les alertes
│
└── Demo Web
    └── Service Nginx utilisé pour tester la supervision HTTP
```

---

## Arborescence du projet

```text
NOLTER-MONITORING-STACK/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       └── alerts.yml
├── alertmanager/
│   └── alertmanager.yml
├── blackbox/
│   └── blackbox.yml
├── grafana/
│   ├── dashboards/
│   │   └── nolter-system-overview.json
│   └── provisioning/
│       ├── dashboards/
│       │   └── dashboard-provider.yml
│       └── datasources/
│           └── prometheus.yml
└── docs/
    ├── architecture.md
    ├── installation.md
    └── troubleshooting.md
```

---

## Prérequis

Avant de lancer la stack, il faut avoir :

- Docker installé ;
- Docker Compose disponible ;
- Git installé ;
- un terminal Bash, PowerShell ou Git Bash.

Sur Windows, il est recommandé d’utiliser Docker Desktop.

---

## Installation rapide

Cloner le repository :

```bash
git clone https://github.com/luigitms/NOLTER-MONITORING-STACK.git
cd NOLTER-MONITORING-STACK
```

Créer le fichier d’environnement :

```bash
cp .env.example .env
```

Modifier le mot de passe Grafana dans le fichier `.env` :

```env
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=ChangeMe123!
```

Lancer la stack :

```bash
docker compose up -d
```

Vérifier que les conteneurs sont bien démarrés :

```bash
docker compose ps
```

---

## Accès aux services

| Service | URL |
|---|---|
| Grafana | http://localhost:3003 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Node Exporter | http://localhost:9100 |
| cAdvisor | http://localhost:8080 |
| Blackbox Exporter | http://localhost:9115 |
| Demo Web | http://localhost:8081 |

Grafana est exposé sur le port **3003** afin d’éviter les conflits avec d’autres services locaux comme Open WebUI.

Prometheus est exposé sur le port **9090** côté machine locale, tout en restant accessible sur le port **9090** à l’intérieur du réseau Docker.

---

## Aperçu de la stack

### Dashboard Grafana

![Dashboard Grafana](docs/assets/grafana-dashboard.png)

### Targets Prometheus

![Targets Prometheus](docs/assets/prometheus-targets.png)

### Règles d’alertes Prometheus

![Alertes Prometheus](docs/assets/prometheus-alerts.png)
![Alertes Prometheus](docs/assets/prometheus-alerts-down.png)

### Alerte visible dans Alertmanager

![Alertmanager](docs/assets/alertmanager-firing.png)

### Métriques Node Exporter

![Node Exporter](docs/assets/node-exporter-metrics.png)

### cAdvisor

![cAdvisor](docs/assets/cadvisor-overview.png)

### Service de démonstration Nginx

![Demo Web](docs/assets/demo-web.png)

---

## Identifiants Grafana

Par défaut, les identifiants sont définis dans le fichier `.env`.

Exemple :

```text
Utilisateur : admin
Mot de passe : ChangeMe123!
```

Le fichier `.env` ne doit pas être poussé sur GitHub.

Seul le fichier `.env.example` est versionné afin de fournir un exemple de configuration.

---

## Vérifier Prometheus

Ouvrir Prometheus :

```text
http://localhost:9090
```

Aller dans :

```text
Status > Target health
```

Les targets attendues sont :

```text
prometheus
node-exporter
cadvisor
blackbox-http
```

Chaque target doit être en état :

```text
UP
```

Le job `blackbox-http` doit contenir plusieurs targets HTTP, par exemple :

```text
http://demo-web
https://example.com
https://google.com
```

---

## Vérifier les métriques Prometheus

Dans Prometheus, aller dans :

```text
Query
```

Puis tester quelques requêtes.

Vérifier l’état des targets :

```promql
up
```

Vérifier les probes HTTP de Blackbox Exporter :

```promql
probe_success
```

Vérifier uniquement le service de démonstration :

```promql
probe_success{instance="http://demo-web"}
```

Vérifier les métriques CPU :

```promql
node_cpu_seconds_total
```

Vérifier les métriques mémoire :

```promql
node_memory_MemTotal_bytes
```

Vérifier les métriques des conteneurs Docker :

```promql
container_cpu_usage_seconds_total
```

---

## Vérifier Grafana

Ouvrir Grafana :

```text
http://localhost:3003
```

La datasource Prometheus est provisionnée automatiquement via :

```text
grafana/provisioning/datasources/prometheus.yml
```

Cela permet à Grafana de se connecter directement à Prometheus sans configuration manuelle.

La stack inclut également un dashboard Grafana provisionné automatiquement :

```text
Dashboards > Nolter Monitoring > Nolter System Overview
```

Ce dashboard permet de visualiser :

- l’état des targets Prometheus ;
- l’utilisation CPU ;
- l’utilisation mémoire ;
- l’utilisation disque ;
- l’évolution CPU/RAM ;
- l’état des services supervisés.

---

## Vérifier Alertmanager

Ouvrir Alertmanager :

```text
http://localhost:9093
```

Au démarrage, il est normal qu’aucune alerte ne soit affichée si tous les services fonctionnent.

Dans Prometheus, les règles d’alertes sont visibles dans :

```text
Alerts
```

Si les règles sont en état :

```text
INACTIVE
```

cela signifie qu’elles sont bien chargées, mais qu’aucune condition d’alerte n’est actuellement déclenchée.

---

## Alertes incluses

Le fichier suivant contient les règles d’alerting :

```text
prometheus/rules/alerts.yml
```

Alertes configurées en V1.0 :

| Alerte | Condition |
|---|---|
| InstanceDown | Une cible Prometheus ne répond plus |
| EndpointDown | Un service HTTP/HTTPS testé par Blackbox Exporter ne répond plus |
| HighCpuUsage | CPU supérieur à 80 % |
| HighMemoryUsage | RAM supérieure à 85 % |
| LowDiskSpace | Disque utilisé à plus de 85 % |

En V1.0, Alertmanager est configuré avec un receiver par défaut, sans notification externe.

Les notifications par email, Discord, Teams ou Telegram pourront être ajoutées dans une future version.

---

## Service de démonstration

La stack inclut un service web de démonstration basé sur Nginx :

```text
http://localhost:8081
```

Ce service permet de tester la supervision HTTP avec Blackbox Exporter.

Prometheus surveille ce service via la target interne Docker :

```text
http://demo-web
```

Il ne faut pas utiliser `localhost:8081` dans la configuration Prometheus, car Prometheus tourne dans un conteneur Docker.

Depuis Prometheus, le nom du service Docker est donc :

```text
http://demo-web
```

---

## Tester une panne volontaire

Arrêter le service de démonstration :

```bash
docker stop nolter-demo-web
```

Dans Prometheus, exécuter la requête suivante :

```promql
probe_success{instance="http://demo-web"}
```

Résultat attendu :

```text
0
```

Cela signifie que le service est détecté comme indisponible.

Après environ une minute, l’alerte suivante doit passer en état actif dans Prometheus :

```text
EndpointDown
```

Elle peut d’abord apparaître en état :

```text
PENDING
```

puis passer en :

```text
FIRING
```

L’alerte doit ensuite être visible dans Alertmanager.

Redémarrer le service :

```bash
docker start nolter-demo-web
```

Après quelques secondes, la même requête doit retourner :

```text
1
```

Cela signifie que le service est de nouveau disponible.

---

## Supervision HTTP avec Blackbox Exporter

La supervision HTTP est configurée dans :

```text
prometheus/prometheus.yml
```

Exemple de targets :

```yaml
- http://demo-web
- https://example.com
- https://google.com
```

Ces URLs peuvent être remplacées par des sites clients ou services internes :

```yaml
- https://site-client.fr
- https://intranet-client.local
- https://application-metier.fr
```

Pour vérifier l’état des probes HTTP :

```promql
probe_success
```

Valeurs possibles :

```text
1 = service disponible
0 = service indisponible
```

---

## Vérifier Node Exporter

Node Exporter expose les métriques système sur :

```text
http://localhost:9100/metrics
```

Cette page affiche de nombreuses métriques au format Prometheus.

Exemples de métriques disponibles :

```text
node_cpu_seconds_total
node_memory_MemTotal_bytes
node_filesystem_size_bytes
node_network_receive_bytes_total
```

Sur Windows avec Docker Desktop, Node Exporter expose principalement les métriques de l’environnement Linux utilisé par Docker/WSL.

Pour superviser précisément un hôte Windows, il faudra ajouter Windows Exporter dans une future version.

---

## Vérifier cAdvisor

cAdvisor expose une interface web sur :

```text
http://localhost:8080
```

Il permet de visualiser l’utilisation des ressources des conteneurs Docker.

Exemples de métriques disponibles dans Prometheus :

```promql
container_cpu_usage_seconds_total
```

```promql
container_memory_usage_bytes
```

```promql
container_last_seen
```

---

## Commandes utiles

Démarrer la stack :

```bash
docker compose up -d
```

Arrêter la stack :

```bash
docker compose down
```

Voir les conteneurs :

```bash
docker compose ps
```

Voir les logs Prometheus :

```bash
docker compose logs prometheus
```

Voir les logs Grafana :

```bash
docker compose logs grafana
```

Voir les logs Alertmanager :

```bash
docker compose logs alertmanager
```

Voir les logs de tous les services :

```bash
docker compose logs
```

Redémarrer un service :

```bash
docker compose restart grafana
```

Redémarrer toute la stack :

```bash
docker compose down
docker compose up -d
```

---

## Sécurité

Cette stack est conçue pour un environnement local, de test ou de démonstration.

Pour un usage en production, il est recommandé de :

- ne pas exposer Prometheus publiquement ;
- ne pas exposer Alertmanager publiquement ;
- protéger Grafana avec un mot de passe fort ;
- placer Grafana derrière un VPN ou un reverse proxy sécurisé ;
- activer HTTPS ;
- limiter les ports ouverts ;
- sauvegarder régulièrement les volumes Docker ;
- documenter les accès et les procédures de restauration.

Le fichier `.env` est ignoré par Git afin d’éviter de publier des identifiants.

---

## Cas d’usage

Cette stack peut être utilisée pour :

- superviser un serveur Docker ;
- superviser une VM Linux ;
- suivre la disponibilité d’un site vitrine ;
- surveiller les ressources système ;
- visualiser les métriques dans Grafana ;
- tester une panne volontaire ;
- créer une base de monitoring pour une TPE/PME ;
- démontrer une compétence en supervision IT.

---

## Tests réalisés

Les éléments suivants ont été vérifiés :

```text
Grafana OK
Dashboard Grafana provisionné automatiquement OK
Prometheus OK
Règles d’alertes Prometheus chargées OK
Node Exporter OK
cAdvisor OK
Blackbox Exporter OK
Service Demo Web OK
Test de panne volontaire avec probe_success OK
```

Les règles d’alertes apparaissent en état `INACTIVE` lorsque tous les services fonctionnent correctement.

---

## Limites de la V1.0

Cette V1.0 est volontairement simple.

Elle ne couvre pas encore :

- la supervision native Windows avec Windows Exporter ;
- l’envoi d’alertes par email ou Discord ;
- des dashboards Grafana avancés ;
- le déploiement automatique avec Ansible ;
- le reverse proxy HTTPS ;
- la sauvegarde automatisée des données Grafana et Prometheus ;
- la supervision distante de plusieurs serveurs.

Ces éléments pourront être ajoutés dans les prochaines versions.

---

## Roadmap

- [x] Déploiement Docker Compose
- [x] Prometheus
- [x] Grafana
- [x] Node Exporter
- [x] cAdvisor
- [x] Blackbox Exporter
- [x] Alertmanager
- [x] Service web de démonstration
- [x] Règles d’alerting basiques
- [x] Datasource Grafana provisionnée automatiquement
- [x] Dashboard Grafana préconfiguré
- [x] Test de panne volontaire documenté
- [ ] Alertes Discord
- [ ] Alertes email
- [ ] Supervision Windows avec Windows Exporter
- [ ] Déploiement automatisé avec Ansible
- [ ] Reverse proxy HTTPS
- [ ] Sauvegarde automatisée
- [ ] Supervision de plusieurs machines distantes

---

## Objectif professionnel

Ce projet démontre la capacité à déployer, documenter et maintenir une solution de supervision simple pour une petite infrastructure IT.

Il s’inscrit dans une logique de services pour les TPE/PME autour de :

- l’administration système ;
- la supervision ;
- la continuité de service ;
- l’automatisation ;
- la documentation technique ;
- la détection d’incidents.

---

## Auteur

Projet réalisé par **Nolter Services**.

L’objectif est de proposer des solutions simples, documentées et réutilisables pour accompagner les petites entreprises dans la gestion de leur infrastructure informatique.