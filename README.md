# Prédiction des arrivées et des retards portuaires

Pipeline Big Data de bout en bout qui **prédit en temps réel le nombre d'heures restant avant l'arrivée d'un navire** dans trois ports de Chypre : **Limassol, Larnaca et Vasiliko**.

Un port organise ses quais, ses pilotes et ses remorqueurs selon l'heure d'arrivée annoncée des navires, souvent imprécise. Le modèle l'estime à partir de chaque nouvelle position AIS.

![Architecture du projet : données AIS, Kafka, voie froide (HDFS, Spark SQL et Spark ML), voie chaude (Spark Streaming), PostgreSQL et tableau de bord Streamlit](docs/images/architecture-projet.png)

- **Voie froide** (étapes 3 et 4) : conserve l'historique, calcule les indicateurs et entraîne le modèle.
- **Voie chaude** (étape 5) : charge ce modèle et prédit en temps réel.

**Technologies :** Kafka · HDFS (2 DataNodes, réplication 2) · Spark 3.5.7 (SQL, ML, Structured Streaming) · PostgreSQL · Streamlit · Docker Compose.

## Données

[AIS2ETA](https://github.com/cut-dicl/ais2eta) (licence Apache 2.0) : environ 1 million d'observations AIS, 99 navires, 113 escales, juillet et août 2020.

## Résultats

Test sur les escales les plus récentes, jamais vues à l'entraînement (échantillon de 30 % des observations) :

| Modèle | MAE (h) | RMSE (h) | R² |
|---|---|---|---|
| Référence (médiane par port) | 5,97 | 7,24 | 0,024 |
| **Forêt aléatoire (retenue)** | **0,96** | **1,35** | **0,966** |

La régression linéaire et le gradient boosting ont aussi été comparés en validation. En temps réel, la latence médiane est d'environ 3 s, et un test d'arrêt brutal n'a produit ni perte ni doublon.

## Lancement

Prérequis : Docker Desktop (Compose v2), au moins 4 Go de mémoire pour Docker et 8 Go de disque libre.

```bash
# 1. Démarrer le cluster
docker compose up -d --build

# 2. Télécharger et préparer les données
docker compose run --rm ingestion ingestion.download
docker compose run --rm ingestion ingestion.prepare --output data/prepared/full --source-timezone UTC --limit 0

# 3. Archiver le flux dans HDFS
docker compose --profile streaming up -d stream-archive
docker compose run --rm ingestion ingestion.producer --batch data/prepared/full --publish --include-labels --rate 0
# attendre la fin de l'archivage, puis :
docker compose stop stream-archive

# 4. Indicateurs (Spark SQL) et entraînement (Spark ML)
docker compose run --rm batch /opt/app/batch/indicators.py
docker compose run --rm batch /opt/app/batch/train_model.py --sample 0.3

# 5. Prédire en temps réel
docker compose --profile streaming up -d stream-predict
docker compose run --rm ingestion ingestion.slice_batch --batch data/prepared/full --output data/prepared/live --from-time 2020-08-25T00:00:00Z
docker compose run --rm ingestion ingestion.producer --batch data/prepared/live --publish --rate 20

# Arrêter (les données sont conservées)
docker compose --profile streaming --profile batch down
```

| Interface | Adresse |
|---|---|
| Tableau de bord | http://localhost:8501 |
| HDFS | http://localhost:9870 |
| Spark | http://localhost:8080 |

## Organisation

```
ingestion/   préparation du CSV et producteur Kafka
streaming/   archivage HDFS (voie froide) et prédiction (voie chaude)
batch/       indicateurs Spark SQL et entraînement Spark ML
common/      configuration, schémas, variables du modèle, PostgreSQL
dashboard/   application Streamlit
infra/       Dockerfiles, configuration Spark et Hadoop, schéma SQL
docs/        documentation et résultats
```

Pour aller plus loin : [architecture](docs/architecture.md) · [données](docs/donnees.md)


