# Pipeline ML reproductible

Oussama Felouach

Ce TP entraîne une régression logistique avec scikit-learn. Par défaut, il charge Iris sans téléchargement, sépare les données de façon stratifiée et conserve 20 % des observations pour le test. La configuration se trouve dans `config/train.yaml`.

## Démarrer

Depuis la racine du dépôt, avec Python 3.11 sous PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
python scripts/train.py
python scripts/evaluate.py
```

Sous Linux et macOS, l’environnement s’active avec `source .venv/bin/activate`.

## Résultats

L’entraînement écrit dans `artifacts/` le modèle `model.joblib`, les métriques du jeu de test dans `metrics.json` et la matrice de confusion de ce même jeu. Le script d’évaluation produit `report.json` sur l’ensemble des données, y compris les observations d’entraînement. Pour comparer les performances hors entraînement, utiliser `metrics.json`.

Pour essayer un autre jeu de données, placer un CSV à variables numériques dans `data/` et renseigner `data.kind: csv`, `data.path` et `data.target` dans `config/train.yaml`.
