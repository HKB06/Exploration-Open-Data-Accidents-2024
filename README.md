TP1 – Exploration augmentée d’un dataset Open Data
==================================================

## 📊 Dataset choisi

**Accidents corporels de la circulation routière – France (2024)**  
**Source** : [`https://www.data.gouv.fr/`](https://www.data.gouv.fr/)

Le dataset est fourni sous forme de fichiers CSV et est placé dans le dossier `data/`.

---

## 🎯 Objectif du TP

L’objectif de ce TP est d’explorer un dataset Open Data réel en combinant :

- **Python** pour l’analyse de données  
- **DuckDB** pour le chargement efficace de fichiers volumineux  
- **Pandas** pour la manipulation des données  
- **Plotly** pour la visualisation interactive  
- **Un LLM local (Ollama)** pour assister l’exploration et l’interprétation des données  

Les objectifs pédagogiques sont :

- Charger et explorer un jeu de données volumineux  
- Identifier des problèmes de qualité des données  
- Réaliser des analyses exploratoires (EDA)  
- Produire des visualisations pertinentes  
- Utiliser une IA locale pour enrichir l’analyse (questions, interprétation, idées)  

---

## 🛠️ Prérequis

- **Python** : version 3.10 ou supérieure  
- **uv** (gestionnaire de dépendances Python)  
- **Ollama** installé et fonctionnel  
- **Système** : Windows, Linux ou macOS  

---

## 🚀 Installation du projet

Dans un terminal, à la racine du projet :

```bash
uv sync
```

Cela installe automatiquement toutes les dépendances définies dans `pyproject.toml`.

Pour lancer Jupyter Notebook :

```bash
uv run jupyter notebook
```

Ouvrez ensuite le fichier `exploration.ipynb`.

---

## ⚙️ Configuration IA (Ollama)

Ce projet utilise **Ollama** en local.  
👉 Aucune clé API et aucun fichier `.env` ne sont nécessaires.

### Lancer Ollama

Avant d’utiliser le notebook, lancez le modèle dans un terminal :

```bash
ollama run mistral
```

L’API locale est accessible à l’adresse :

`http://localhost:11434`

### Modèle utilisé

- **Modèle** : `mistral`  
- Les appels sont effectués via la bibliothèque **LiteLLM**  

---

## 📁 Structure du projet

```text
tp1-exploration/
├── .venv/                   # Environnement virtuel (créé par uv)
├── data/                    # Données CSV du dataset
├── .gitignore               # Fichiers ignorés par Git
├── .python-version          # Version de Python
├── exploration.ipynb        # Notebook principal d'exploration
├── main.py                  # Script Python simple de test
├── pyproject.toml           # Dépendances et configuration du projet
├── README.md                # Documentation du projet
├── test_setup.ipynb         # Vérification de l'environnement et d'Ollama
└── uv.lock                  # Fichier de verrouillage uv
```

---

## ▶️ Description des fichiers

### `exploration.ipynb`

Notebook principal contenant :

- Chargement du dataset avec **DuckDB**  
- Analyse exploratoire des données  
- Identification des problèmes de qualité  
- Nettoyage des valeurs manquantes  
- Visualisations **Plotly**  
- Questions posées à l’IA (via **Ollama**)  
- Analyses libres (Partie 2.4)  

Toutes les cellules sont commentées pour expliquer le rôle de chaque étape.

### `test_setup.ipynb`

Notebook de test permettant de vérifier :

- Le bon fonctionnement de Python et des dépendances  
- La communication avec **Ollama** via **LiteLLM**  
- La réponse du modèle `mistral`  

### `main.py`

Script Python minimal servant de point d’entrée et de test du projet.

---

## 🧪 Workflow suivi

1. Vérification de l’environnement avec `test_setup.ipynb`  
2. Chargement du dataset depuis le dossier `data/`  
3. Exploration et nettoyage des données dans `exploration.ipynb`  
4. Utilisation du LLM local pour :  
   - Comprendre le dataset  
   - Identifier des problèmes de qualité  
   - Proposer des analyses  
   - Aider à l’interprétation des résultats  
5. Réalisation de visualisations interactives  
6. Analyses libres supplémentaires (Partie 2.4)  

---

## 👤 Auteur

- **Hugo Khaled Brotons**   


