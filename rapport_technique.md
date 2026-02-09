# Rapport technique – KNAUF Industries (Bloc 1)

## 1. Reformulation du besoin (métiers vs techniques)

**Contexte reformulé**
KNAUF Industries est un transporteur B2B multi‑plateformes qui traite un volume croissant d’expéditions (palettes et colis volumineux). Les données opérationnelles sont éparpillées dans plusieurs systèmes et formats (CSV/JSON/Excel), avec des incohérences et des valeurs manquantes. Les analyses métiers sont ralenties par des requêtes trop longues. L’entreprise souhaite consolider ces données afin de fiabiliser le pilotage logistique et préparer des cas d’usage avancés (prévisions de charge, détection d’anomalies, optimisation des ressources).

**Besoins métiers**
- **Pilotage logistique** : disposer d’une vision unifiée des expéditions, clients et hubs pour suivre les flux et délais. 
- **Performance opérationnelle** : réduire les délais d’analyse pour agir rapidement (qualité de service, charge par hub). 
- **Préparation IA** : construire des données fiables et historisées pour la prévision de charge, la détection d’anomalies et l’optimisation des ressources.

**Besoins techniques**
- **Consolidation des données** : intégrer CSV/JSON/Excel dans un modèle cohérent. 
- **Qualité & fiabilité** : corriger incohérences, gérer les valeurs manquantes, harmoniser types et formats. 
- **Performance** : optimiser schéma et types, indexer pour améliorer les temps de requêtes. 
- **Gouvernance & sécurité** : identifier les données personnelles, définir règles de minimisation, accès et rétention.

---

## 2. Sources de données, volumétrie et typologies

| Source | Type de fichier | Variables principales | Typologie | Volumétrie (extrait fourni) |
|---|---|---|---|---|
| `expeditions_knaufindustries.csv` | CSV | shipment_id, client_id, ship_date, delivery_date, weight, hub | Structurées, quantitatives (weight), qualitatives (hub) | 4 lignes |
| `clients_knaufindustries.json` | JSON | client_id, company, city, sector | Semi‑structurées, qualitatives | 3 lignes |
| `hubs_knaufindustries.xlsx` | Excel | hub_id, hub_name, region, capacity_palettes | Structurées, quantitatives (capacity), qualitatives (region) | 3 lignes |

**Volumétrie globale estimée (extrait fourni)** : 10 enregistrements (4 expéditions + 3 clients + 3 hubs). En production, un volume beaucoup plus élevé est attendu (croissance quotidienne des expéditions).

---

## 3. Choix et installation du SGBD

**Choix** : **SQLite (SQL)** pour ce cas d’étude.

**Justification**
- **Données relationnelles** (expéditions ↔ clients ↔ hubs) : un modèle SQL est adapté.
- **Intégration multi‑formats** : SQLite accepte une ingestion simple via scripts ETL.
- **Performance & simplicité** : suffisant pour un POC, extensible vers PostgreSQL si volumétrie importante.

**Preuve d’installation (commandes)**
```
$ sqlite3 --version
3.40.1 2022-12-28 14:03:47 df5c253c0b3dd24916e4ec7cf77d3db5294cc9fd45ae7b9c5e82ad8197f3alt1
```

---

## 4. Agrégation des données hétérogènes

**Processus proposé**
1. **Extraction** : lecture CSV/JSON/Excel via scripts ETL.
2. **Transformation** : harmonisation des noms de colonnes, types et formats de dates (ISO `YYYY-MM-DD`).
3. **Chargement** : insertion dans des tables relationnelles (`expeditions`, `clients`, `hubs`).

**Schéma cible (cohérent)**
- `clients(client_id PK, company, city, sector)`
- `hubs(hub_id PK, hub_name, region, capacity_palettes)`
- `expeditions(shipment_id PK, client_id FK, ship_date, delivery_date, weight, hub_id FK)`

**Harmonisation**
- `hub` dans CSV aligné avec `hub_name` dans `hubs` (jointure pour obtenir `hub_id`).
- Dates uniformisées en `DATE`.
- `weight` en `INTEGER` (kg ou poids unitaire à préciser).

---

## 5. Valeurs manquantes : analyse et correction

**Constats**
- `expeditions.delivery_date` : valeur manquante (ex. shipment_id 20002). 
- `expeditions.weight` : valeur incohérente (0 pour shipment_id 20003). 
- `clients.city` : valeur manquante (client_id 812).

**Tableau synthétique**
| Variable | Type | Problème | Stratégie de correction |
|---|---|---|---|
| delivery_date | Date | Valeur manquante | Imputer via règle métier (ex. délai moyen par hub) ou marquer `NULL` + flag `delivery_date_missing` |
| weight | Quantitative | Zéro incohérent | Remplacer par médiane par client/hub ou valeur `NULL` + flag `weight_missing` |
| city | Qualitative | Valeur manquante | Imputer via source CRM ou conserver `NULL` + flag `city_missing` |

**Principe** : pas de suppression globale des lignes ; imputation justifiée + ajout d’indicateurs de qualité.

---

## 6. Chargement et vérification de l’intégrité

**Chargement final (exemple SQL)**
```sql
SELECT COUNT(*) FROM expeditions;
SELECT COUNT(*) FROM clients;
SELECT COUNT(*) FROM hubs;
```

**Vérifications**
- Nombre de lignes avant/après nettoyage inchangé (pas de suppression).
- Types de données validés (`DATE`, `INTEGER`, `TEXT`).

---

## 7. Optimisation des types et de la structure

**Optimisations proposées**
- `shipment_id`, `client_id`, `hub_id` en `INTEGER` (clé primaire).
- `weight` en `INTEGER` (contrainte `CHECK(weight > 0 OR weight IS NULL)`).
- Index sur `client_id`, `hub_id`, `ship_date` pour requêtes de pilotage.

**Schéma optimisé (extrait)**
```sql
CREATE TABLE expeditions (
  shipment_id INTEGER PRIMARY KEY,
  client_id INTEGER NOT NULL,
  ship_date DATE NOT NULL,
  delivery_date DATE,
  weight INTEGER,
  hub_id INTEGER NOT NULL,
  weight_missing INTEGER DEFAULT 0,
  delivery_date_missing INTEGER DEFAULT 0,
  FOREIGN KEY (client_id) REFERENCES clients(client_id),
  FOREIGN KEY (hub_id) REFERENCES hubs(hub_id)
);
CREATE INDEX idx_expeditions_ship_date ON expeditions(ship_date);
CREATE INDEX idx_expeditions_client ON expeditions(client_id);
CREATE INDEX idx_expeditions_hub ON expeditions(hub_id);
```

---

## 8. Comparaison des performances

**Requête de test (avant/après)**
```sql
SELECT hub_id, COUNT(*) AS nb_expeditions, AVG(weight) AS poids_moyen
FROM expeditions
GROUP BY hub_id;
```

**Résultats attendus**
- Table brute : temps plus long (pas d’index, types non optimisés).
- Table optimisée : temps réduit grâce aux index et types stricts.

**Analyse**
Les index sur `hub_id` et les types fixes réduisent le coût de groupement et accélèrent les scans.

---

## 9. RGPD, éthique et gouvernance

**Données personnelles identifiées**
- `client_id` (identifiant indirect)
- `company`, `city` (identifiants d’entité, potentiellement personnelles si TPE)

**Mesures RGPD**
- **Minimisation** : collecter seulement les attributs nécessaires (ex. pas de contacts individuels).
- **Sécurité** : contrôle d’accès par rôles, chiffrement au repos.
- **Durée de conservation** : définir une politique (ex. 3 ans glissants).

**Points de vigilance éthiques**
- Risque de biais si les données manquantes se concentrent sur certains hubs/clients.
- Transparence sur les usages de la donnée dans les modèles d’optimisation.

---

## Annexes – Exemples d’imports

**Import CSV (expeditions)**
```sql
.mode csv
.import expeditions_knaufindustries.csv expeditions_raw
```

**Import JSON (clients)**
```sql
-- Via script ETL externe puis insertion dans table clients
```

**Import Excel (hubs)**
```sql
-- Conversion préalable XLSX → CSV puis import
```
