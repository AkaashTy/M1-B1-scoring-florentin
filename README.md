# M1-B1 — Squelette repo (Pyrenex Crédit scoring)

## 🔁 Reproduire l'entraînement (3 commandes)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python src/train.py --config balanced
```
> Produit `models/pyrenex_risk_v2_balanced.joblib`, le modèle livré en est la copie (`pyrenex_risk_v2.joblib/.json`).

## 🧾 Les 3 preuves

### Preuve 1 — Baseline 2017 vs v2
| Métrique | baseline 2017 (test 2017, chiffres de son README) | v2 (holdout) | Variation |
|---|---|---|---|
| F1 macro | 0.50 | 0.61 | +0.11 |
| ROC-AUC | 0.73 | 0.73 | ≈ 0 |
| Rappel défaut | 0.05 | 0.65 | +0.60 |
| Précision défaut | 0.61 | 0.33 | −0.28 |

Les deux jeux diffèrent : test 2017 de 2 400 lignes pour la baseline, holdout 2025 de 6 000 lignes pour v2

### Preuve 2 — Sortie de `python contract_test.py`
```text
Contract test OK — shapes valides, probas dans [0,1], stabilité confirmée.
Robustesse OK — modalités inconnues, valeurs manquantes et colonnes dans le désordre acceptées.
Anti-fuite OK — cible hors des features, prétraitement appris sur le train interne seul.
```
- **Robustesse** : garantit que le modèle ne plante pas en production face à des données réelles « sales » (modalité jamais vue, champ vide, colonnes dans un autre ordre), car le Pipeline impute, ignore l'inconnu et sélectionne les colonnes par leur nom.
- **Anti-fuite** : garantit que les scores annoncés sont honnêtes : le prétraitement n'a vu que le train interne (ni le test interne ni le holdout), contrairement au v1 qui avait appris son prétraitement sur tout le dataset.

### Preuve 3 — Taille et sha256 du modèle committé
```text
3441430 53977caf70ba98417aaa7e85acb549c1cb22ca49423ead273380bd28cea79dca
```