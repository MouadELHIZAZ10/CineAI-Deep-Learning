# 🎬 CinéAI — Plateforme d'Analyse Cinématographique

> Plateforme d'aide à la décision éditoriale propulsée par le Deep Learning.  
> Projet final · ESTIAM Lyon · Master Big Data & IA · 2025-2026

---

## 📋 Description

CinéAI est une plateforme multimodale qui analyse les films sous 4 angles grâce à des modèles de Deep Learning :

| Module | Données | Modèle Custom | Modèle Pré-entraîné | Score |
|---|---|---|---|---|
| Analyse de sentiment | Texte (critiques) | Bi-LSTM (TF) | DistilBERT (HuggingFace) | 86.92% / 89.00% |
| Prédiction Box Office | Tabulaire (TMDB) | MLP (TF) | Random Forest (sklearn) | R²=0.628 |
| Classification d'affiches | Images (TMDB) | CNN 3 blocs (TF) | EfficientNetB0 (TF) | 36.75% / 24.50% |
| Tendances de popularité | Série temporelle | LSTM (TF) | Régression Linéaire | RMSE=25.05 |

---

## 🗂️ Structure du projet

```
CineAI/
├── notebooks/
│   ├── CineAI_Notebook1_Sentiment.ipynb      # Texte — Bi-LSTM vs DistilBERT
│   ├── CineAI_Notebook2_BoxOffice.ipynb      # Tabulaire — MLP vs Random Forest
│   ├── CineAI_Notebook3_Images.ipynb         # Images — CNN vs EfficientNetB0
│   ├── CineAI_Notebook4_TimeSeries.ipynb     # TimeSeries — LSTM vs Régression
│   └── CineAI_Notebook5_Synthese.ipynb       # Synthèse comparative
├── models/                                    # Modèles entraînés (.keras / .pkl)
│   ├── sentiment_model.keras
│   ├── tokenizer.pkl
│   ├── sentiment_config.json
│   ├── boxoffice_rf_model.pkl
│   ├── boxoffice_scaler.pkl
│   ├── boxoffice_columns.pkl
│   ├── genre_cnn_model.keras
│   ├── genre_efficientnet_model.keras
│   ├── genre_config.json
│   ├── trends_lstm_model.keras
│   ├── trends_scaler.pkl
│   └── trends_config.json
├── app.py                                     # Interface Streamlit
├── requirements.txt
└── README.md
```

---

## 🚀 Installation & Lancement

```bash
# Cloner le repo
git clone https://github.com/TON_USERNAME/CineAI-Deep-Learning.git
cd CineAI-Deep-Learning

# Installer les dépendances
pip install -r requirements.txt

# Lancer l'app
streamlit run app.py
```

---

## 🧠 Stack technique

| Catégorie | Technologies |
|---|---|
| Deep Learning | TensorFlow 2.x, Keras |
| NLP | HuggingFace Transformers, DistilBERT |
| Vision | EfficientNetB0, ImageNet |
| ML classique | Scikit-learn, Random Forest |
| Données | TMDB 5000, IMDb 50K |
| Interface | Streamlit |
| Visualisation | Plotly |

---

## 📊 Datasets

- **IMDb** : 50 000 critiques de films (HuggingFace `datasets`)
- **TMDB 5000** : métadonnées de 5000 films (Kaggle via `kagglehub`)
- **Affiches TMDB** : images téléchargées via CDN `image.tmdb.org`

---

## 📁 Notebooks Colab

Les notebooks sont conçus pour tourner sur **Google Colab** avec GPU T4 :

1. Ouvrir [colab.research.google.com](https://colab.research.google.com)
2. `Fichier → Ouvrir → Upload` → sélectionner le `.ipynb`
3. `Runtime → Change runtime type → T4 GPU`
4. `Runtime → Run all`

---

## 🏗️ Architecture des modèles

### Bi-LSTM (Sentiment)
```
Embedding(20000, 128) → SpatialDropout1D → Bidirectional(LSTM(64)) → Dense(1, sigmoid)
```

### MLP (Box Office)
```
Dense(256, ReLU) → BN → Dropout → Dense(128, ReLU) → BN → Dropout → Dense(1, linear)
```

### CNN (Genre par affiche)
```
[Conv2D(32)×2 → BN → MaxPool → Dropout] × 2 → Conv2D(128) → GAP → Dense(4, softmax)
```

### LSTM (Tendances)
```
LSTM(64) → Dropout → Dense(32, ReLU) → Dense(1, linear)
```

---

## 📈 Résultats comparatifs

### Custom vs Pré-entraîné

| Domaine | Custom | Pré-entraîné | Gagnant |
|---|---|---|---|
| Texte | Bi-LSTM 86.92% | DistilBERT 89.00% | Pré-entraîné (+2.1%) |
| Images | CNN 36.75% | EfficientNetB0 24.50% | **Custom** (+12.25%) |

> **Finding** : sur les images d'affiches, le CNN custom surpasse EfficientNetB0 pré-entraîné. Les features ImageNet ne transfèrent pas bien sur les compositions visuelles des affiches de films.

---

## ⚠️ Limites identifiées

- **Box office** : facteurs externes non capturés (marketing, météo, concurrence)
- **Images** : ~600 affiches d'entraînement → accuracy limitée à 36.75%
- **TimeSeries** : série de 150 points seulement → LSTM sous-exploité

---

## 🔮 Perspectives

- Intégrer les données Twitter/X pour le sentiment
- Augmenter le dataset affiches à 5000+ images via TMDB API
- Déployer sur Streamlit Cloud pour accès public

---

*Projet réalisé dans le cadre du cours Deep Learning — ESTIAM Lyon 2026*
