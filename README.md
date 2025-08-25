# Books to Scrape — Scraping & EDA

Un mini-projet de **web scraping** en Python sur le site _[Books to Scrape](http://books.toscrape.com)_ afin de collecter les livres (titre, prix, note, disponibilité, catégorie, lien), d’enregistrer un **jeu de données propre** (CSV) et d’effectuer une **exploration visuelle** rapide (EDA).

> **Pourquoi ce site ?** Il est explicitement conçu pour l’apprentissage et les tests de scraping (pas d’authentification, structure HTML stable).

---

## 🎯 Objectifs

- Extraire les informations de **toutes les catégories**, avec **pagination**.
- Construire des **URLs absolues** correctes vers chaque livre.
- (Optionnel) Récupérer la **description** de chaque livre depuis la page produit.
- Sauvegarder les données au format **CSV** et générer quelques **graphiques** simples.

---

## 🧰 Tech & dépendances

- Python 3.9+ (3.10 recommandé)
- `requests` — HTTP
- `beautifulsoup4` — parsing HTML
- `pandas` — manipulation de données
- `matplotlib` (et éventuellement `seaborn`) — visualisation
- `jupyter` — exécution du notebook

Installation rapide :

```bash
# Option 1 — venv
python -m venv .venv
source .venv/bin/activate  # sous Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install requests beautifulsoup4 pandas matplotlib seaborn jupyter

# Option 2 — conda
conda create -n books-scrape python=3.10 -y
conda activate books-scrape
pip install requests beautifulsoup4 pandas matplotlib seaborn jupyter
```

---

## 📦 Structure recommandée du projet

```
.
├── notebooks/
│   └── scraping_books.ipynb       # Notebook principal (scraping + EDA)
├── data/
│   └── raw/                       # (optionnel) pages HTML cache
├── outputs/
│   ├── books.csv                  # Données finales
│   └── figures/                   # Graphiques exportés
├── README.md
└── requirements.txt               # (optionnel)
```

> Le notebook PDF partagé vient de `notebooks/`. Tu peux renommer/organiser comme ci-dessus pour pérenniser le projet.

---

## 🚀 Utilisation rapide (Notebook)

1. **Ouvre** `scraping_books.ipynb` dans Jupyter / VS Code.
2. **Exécute** les cellules dans l’ordre. Les étapes principales :
   - Récupération des **catégories** (en excluant la racine “Books”).
   - Scraping par **catégorie** avec **pagination**.
   - Création d’une table `pandas` avec les colonnes clés :  
     `Category, Title, Price, Rating, Availability, StockText, StockQty, Link, (Description optionnelle)`
   - Export `CSV` : `outputs/books.csv`.
   - **EDA** : distributions (prix, notes), répartition par catégories, etc.

> **Astuce** : l’extraction des **descriptions** nécessite d’ouvrir chaque page produit (≈1000 requêtes). C’est plus **lent**. Lance-la en option.

---

## 🧠 Fonctions/Concepts importants

- **Pagination sûre** via `urllib.parse.urljoin` :
  - Utiliser `urljoin(url_actuelle, href)` pour construire la page suivante et les liens produits.
  - Évite les URLs cassées du type `http://books.toscrape.com/page-2.html` (chemin `catalogue/` manquant).
- **Sélecteurs CSS** stables :
  - Carte produit (liste) : `article.product_pod`
  - Titre : `article.product_pod h3 a["title"]`
  - Prix : `p.price_color`
  - Note (mots-clés “One”, “Two”, …) : `p.star-rating` → map vers 0–5
  - Disponibilité : `p.instock.availability`
  - Lien relatif produit : `h3 a["href"]` (souvent `../../../...`), à absolutiser avec `urljoin(page_url, href)`
- **Description produit** (page détail) :
  - Présente **après** le header `#product_description` : récupérer le `<p>` suivant (`#product_description + p`).

---

## 🗃️ Schéma des données

| Colonne        | Type     | Description |
|----------------|----------|-------------|
| `Category`     | string   | Nom de la catégorie du livre |
| `Title`        | string   | Titre du livre |
| `Price`        | float    | Prix en livres sterling (£) |
| `Rating`       | int      | Note 0–5 (mapping des classes `One`…`Five`) |
| `Availability` | bool     | `True` si “In stock” détecté |
| `StockText`    | string   | Texte brut de disponibilité |
| `StockQty`     | int?     | Quantité extraite de `StockText` si présente |
| `Link`         | string   | URL absolue de la page produit |
| `Description`  | string?  | (Optionnel) Description depuis la page produit |

---

## 📈 Visualisations fournies (EDA)

- **Distribution des prix** (histogramme + KDE)
- **Disponibilité** (barplot)
- **Distribution des notes** (0–5)
- **Répartition par catégorie** (barplot horizontal)
- **Boxplots prix par catégorie**

> Les graphes sont simplement informatifs pour une première lecture du dataset.

---

## ⚙️ Paramètres utiles

- `BASE = "http://books.toscrape.com/"`
- `RATING_MAP = {'Zero':0, 'One':1, 'Two':2, 'Three':3, 'Four':4, 'Five':5}`
- `timeout` des requêtes HTTP (ex. `requests.get(url, timeout=20)`).

---

## 🐢 Performance & limites

- Le scraping **liste** (sans descriptions) est rapide (≈ 50–150 requêtes selon la pagination).
- L’extraction des **descriptions** est **coûteuse** (≈ 1000 requêtes). À activer seulement si nécessaire.
- Pour accélérer : mise en cache (fichiers `data/raw`), parallélisation raisonnée (attention au fair use), ou limiter à certaines catégories.

---

## ✅ Bonnes pratiques & respect du site

- **Identifier clairement** la finalité pédagogique (ce projet).
- **Limiter la fréquence** des requêtes (petites pauses si besoin).
- **Ne pas surcharger** le serveur (pas de parallélisation agressive).
- Respecter les **conditions d’utilisation** du site et les **lois locales** en matière de scraping.

---

## 🧯 Dépannage (FAQ)

- **URLs de pagination ou de produit cassées** → Vérifier l’usage de `urljoin(url_actuelle, href)` plutôt qu’une concaténation manuelle.
- **`NameError: start_url`** → S’assurer que l’URL de départ est définie avant l’appel (ex. `http://books.toscrape.com/catalogue/page-1.html` si tu fais un scraping par catalogue).
- **Descriptions vides** → Le site n’utilise pas `<meta name="description">`. Cibler `#product_description + p`.
- **Doublons “Books”** → Exclure la racine “Books” lors de la collecte des catégories pour ne garder que les sous-catégories.
- **Problème d’encodage** → Utiliser `r.content` + `html.parser` (BeautifulSoup se charge de l’encodage), ou `r.encoding = 'utf-8'` au besoin.

---

## 🔎 Reproductibilité

- Figer les versions dans `requirements.txt` (exemple) :

```
beautifulsoup4==4.12.3
requests==2.32.3
pandas==2.2.2
matplotlib==3.9.0
seaborn==0.13.2
jupyter==1.0.0
```

- Exporter le notebook en HTML/PDF pour l’archivage des résultats.  
- Sauvegarder `outputs/books.csv` avec un horodatage si tu lances plusieurs runs.

---

## 🪪 Licence & crédits

- Données : _Books to Scrape_ — site de démonstration pour l’apprentissage du scraping.
- Code : libre d’usage à des fins pédagogiques. Ajoute une licence (MIT/Apache-2.0) si tu publies le dépôt.

---

## 💬 Contact

Pour toute question / amélioration : ouvre une _issue_ ou ping dans la discussion du projet.
