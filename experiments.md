# Expériences — M1-B1 Pyrenex Crédit (Lending Club)

> Trace tes runs au fur et à mesure. Format : un bloc par run, avec
> configuration, hyperparamètres, F1 macro et ROC-AUC sur le **test interne
> uniquement** (ce que `train.py` affiche), verdict d'une ligne (la date est
> facultative).
> Commit à chaque run final (pas à chaque essai jetable).
>
> ⚠️ **Règle d'or — comparabilité.** Aucun score holdout dans les blocs `exp_NNN` ; la section finale « holdout » de `experiments.md` est remplie une seule fois, en tâche 5. Cf. mini-cours 04.

---
## exp_000 — Dummy

- **Date** (facultative) : 2026-12-01 16:06
- **Test** :
  - F1 macro : 0.4494
  - ROC-AUC : 0.5000
- **Verdict** : plancher a battre
---

## exp_001 — RF par défaut

- **Date** (facultative) : 2026-12-01 16:06
- **Configuration** : default
- **Hyperparamètres** : tous par défaut, `n_jobs=-1`, `random_state=42`
- **Test interne** :
  - F1 macro : 0.5137
  - ROC-AUC : 0.7157
- **Verdict** : ROC-AUC se rapproche de 1 ce qui veut dire que les exemples sont mieux classés de cette façon (mauvais payeurs mis en avant). Plus de tirage au sort!
la F1 macro a fait une légère amélioration mais garde son défaut de 2017 a savoir répondre majoritairement remboursé. 
EXP_001 fait mieux que le Dummy 

---

## exp_002 — RF balanced

- **Date** (facultative) : 2026-12-01 16:48
- **Configuration** : balanced
- **Hyperparamètres** :   `n_estimators`: 200, `max_depth`: 10, `min_samples_leaf`: 10, `class_weight`: `balanced`, `random_state`: 42, `n_jobs`: -1,
- **Test interne** :
  - F1 macro : 0.6154
  - ROC-AUC : 0.7445
- **Verdict** :EXP_002 fait mieux que EXP_001 (RETENU provisoirement)
Meilleurs résultats du F1 macro et ROC-AUC. Le bond énorme de F1 macro laisse a penser que sa capacité a déterminer les positifs est supérieur (cas : Charged Off )
---
 
## 🏁 Évaluation finale sur holdout (modèle retenu)

> **À remplir une seule fois**, à la tâche 5 du brief, avec la sortie de
> l'appel unique `python src/evaluate.py --update-meta`, **après** avoir
> choisi et promu ton modèle retenu parmi les `exp_NNN` ci-dessus.
> Copie toute la sortie console de cette commande dans la section « holdout » de `experiments.md` : tu ne la relanceras pas, et c'est là que se trouvent la précision de la classe défaut et le rapport de classification.

### Sortie console complète de `python src/evaluate.py --update-meta`

```text
{
  "f1_macro": 0.6106,
  "f1_default": 0.4349,
  "roc_auc": 0.7346,
  "confusion_matrix": [
    [
      3423,
      1474
    ],
    [
      387,
      716
    ]
  ],
  "classification_report": {
    "Remboursé": {
      "precision": 0.8984251968503937,
      "recall": 0.6989993873800285,
      "f1-score": 0.7862639255771219,
      "support": 4897.0
    },
    "Défaut": {
      "precision": 0.3269406392694064,
      "recall": 0.6491387126019945,
      "f1-score": 0.4348618281202551,
      "support": 1103.0
    },
    "accuracy": 0.6898333333333333,
    "macro avg": {
      "precision": 0.6126829180599,
      "recall": 0.6740690499910116,
      "f1-score": 0.6105628768486885,
      "support": 6000.0
    },
    "weighted avg": {
      "precision": 0.7933672856817555,
      "recall": 0.6898333333333333,
      "f1-score": 0.7216645066613012,
      "support": 6000.0
    }
  }
}
```

- **Date** : 2026-12-02 02:12
- **Expérience retenue** : exp_002
- **Modèle persisté** : `models/pyrenex_risk_v2.joblib`
- **Données holdout** : `data/lending_club_holdout.csv` (sha256 …, n=…)
- **Métriques** :
  - F1 macro : …
  - F1 défaut : …
  - ROC-AUC : …
  - Recall défaut : …
- **Matrice de confusion** :

|  | Pred Fully Paid | Pred Charged Off |
|---|---|---|
| **Vrai Fully Paid** | … | … |
| **Vrai Charged Off** | … | … |

- **Comparaison baseline 2017** : (cf. `verdict.md`)