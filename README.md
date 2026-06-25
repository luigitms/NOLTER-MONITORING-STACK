# Nolter Monitoring Stack

Stack de supervision Docker pensée pour les indépendants, TPE et PME.

Ce projet permet de déployer rapidement une base de supervision avec **Prometheus**, **Grafana**, **Alertmanager**, **Node Exporter**, **cAdvisor** et **Blackbox Exporter**.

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

---

## Architecture

```text
Serveur Docker
├── Prometheus
│   ├── Scrape Node Exporter
│   ├── Scrape cAdvisor
│   ├── Scrape Blackbox Exporter
│   └── Envoie les alertes vers Alertmanager
│
├── Grafana
│   └── Affiche les dashboards depuis Prometheus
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
└── Alertmanager
    └── Centralise les alertes
```

---

## Arborescence du projet

```text
nolter-monitoring-stack/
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
│   └── provisioning/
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
git clone https://github.com/VOTRE-COMPTE/nolter-monitoring-stack.git
cd nolter-monitoring-stack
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

Grafana est volontairement exposé sur le port **3003** afin d’éviter les conflits avec d’autres services locaux comme Open WebUI.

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
Status > Targets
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

---

## Alertes incluses

Le fichier suivant contient les règles d’alerting :

```text
prometheus/rules/alerts.yml
```

Alertes configurées en V1.0 :

| Alerte | Condition |
|---|---|
| InstanceDown | Une cible ne répond plus |
| HighCpuUsage | CPU supérieur à 80 % |
| HighMemoryUsage | RAM supérieure à 85 % |
| LowDiskSpace | Disque utilisé à plus de 85 % |

En V1.0, Alertmanager est configuré avec un receiver par défaut, sans notification externe.

Les notifications par email, Discord, Teams ou Telegram pourront être ajoutées dans une future version.

---

## Supervision HTTP avec Blackbox Exporter

La supervision HTTP est configurée dans :

```text
prometheus/prometheus.yml
```

Exemple de targets :

```yaml
- https://example.com
- https://google.com
```

Ces URLs peuvent être remplacées par des sites clients ou services internes :

```yaml
- https://site-client.fr
- https://intranet-client.local
- https://application-metier.fr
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

Voir les logs de tous les services :

```bash
docker compose logs
```

Redémarrer un service :

```bash
docker compose restart grafana
```

---

## Sécurité

Cette stack est conçue pour un environnement local ou de démonstration.

Pour un usage en production, il est recommandé de :

- ne pas exposer Prometheus publiquement ;
- ne pas exposer Alertmanager publiquement ;
- protéger Grafana avec un mot de passe fort ;
- placer Grafana derrière un VPN ou un reverse proxy sécurisé ;
- activer HTTPS ;
- limiter les ports ouverts ;
- sauvegarder régulièrement les volumes Docker.

Le fichier `.env` est ignoré par Git afin d’éviter de publier des identifiants.

---

## Cas d’usage

Cette stack peut être utilisée pour :

- superviser un serveur Docker ;
- superviser une VM Linux ;
- suivre la disponibilité d’un site vitrine ;
- surveiller les ressources système ;
- créer une base de monitoring pour une TPE/PME ;
- démontrer une compétence en supervision IT.

---

## Limites de la V1.0

Cette V1.0 est volontairement simple.

Elle ne couvre pas encore :

- la supervision Windows avec Windows Exporter ;
- l’envoi d’alertes par email ou Discord ;
- les dashboards Grafana personnalisés ;
- le déploiement automatique avec Ansible ;
- le reverse proxy HTTPS ;
- la sauvegarde automatisée des données Grafana et Prometheus.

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
- [x] Règles d’alerting basiques
- [x] Datasource Grafana provisionnée automatiquement
- [ ] Dashboards Grafana préconfigurés
- [ ] Alertes Discord
- [ ] Alertes email
- [ ] Supervision Windows avec Windows Exporter
- [ ] Déploiement automatisé avec Ansible
- [ ] Reverse proxy HTTPS
- [ ] Sauvegarde automatisée

---

## Objectif professionnel

Ce projet démontre la capacité à déployer, documenter et maintenir une solution de supervision simple pour une petite infrastructure IT.

Il s’inscrit dans une logique de services pour les TPE/PME autour de :

- l’administration système ;
- la supervision ;
- la continuité de service ;
- l’automatisation ;
- la documentation technique.

---

## Auteur

Projet réalisé par **Nolter Services**.

L’objectif est de proposer des solutions simples, documentées et réutilisables pour accompagner les petites entreprises dans la gestion de leur infrastructure informatique.