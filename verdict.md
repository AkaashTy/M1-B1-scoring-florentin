# Verdict — Modèle de scoring Pyrenex Crédit v2

## Contexte

Le modèle de 2017 (Pyrenex-risk-v1) perd en performance sur les profils récents : nous l'avons réentraîné sur ~30 k dossiers récents pour décider s'il faut le remplacer.

## Démarche

RandomForest réentraîné sur lending_club_train.csv (~24 k lignes), split stratifié 80/20 (random_state=42), comparé à un DummyClassifier (plancher). Deux configurations testées (default, balanced) ; la meilleure sur le test interne a été évaluée **une seule fois** sur un holdout intact de 6 000 dossiers. Métriques : F1 macro et ROC-AUC (adaptées à une cible déséquilibrée, ~18 % de défauts).


## Verdict chiffré — capacité de tri

| Métrique | baseline 2017 (test 2017, chiffres de son README) | v2 (holdout) | Variation |
|---|---|---|---|
| F1 macro | 0.50 | 0.61 | +0.11 |
| ROC-AUC | 0.73 | 0.73 | ≈ 0 |
| Rappel défaut | 0.05 | 0.65 | +0.60 |
| Précision défaut | 0.61 | 0.33 | −0.28 |

Les deux jeux diffèrent : test 2017 de 2 400 lignes pour la baseline, holdout 2025 de 6 000 lignes pour v2

**Configuration retenue** :  `balanced` | RandomForest, `n_estimators=200`, `max_depth=10`, `min_samples_leaf=10`, `class_weight="balanced"`.

**Seuil de décision utilisé** :0.5 (par défaut)
La précision de la classe défaut se lit dans la sortie console de
`python src/evaluate.py --update-meta`, collée dans la section « holdout » de
`experiments.md`.

## Trade-off explicité au métier

D'après les chiffres qu'on a pu récolter, il y a aura plus de faux positifs, il faut donc être pret a étudier plus de cas potentiellements négatifs. Cette répartition est la bonne si le client est pret a étudier plus de dossiers. Dans cette configuration on favorise les faux négatifs qui seront ensuite etudiés.


## Précautions avant mise en production

- Vérifier que le **schéma d'entrée** en production correspond exactement
  au schéma d'entraînement (cf. `pyrenex_risk_v2.json` → `feature_columns`)
- **Arbitrer le seuil de décision** avec l'équipe métier. Dis explicitement si
  l'arbitrage a eu lieu ou s'il reste à faire.
- Mettre en place un **monitoring** dès le déploiement (cf. M5/M6)
- Surveiller les **variables sensibles** identifiées (FICO, revenu, ancienneté
  d'emploi) — risque de disparate impact à auditer (M2/M7)

## Recommandation

✅ **Remplacer Pyrenex-risk-v1** par v2 *OU* ⛔ **Ne pas remplacer** —
un modèle qui laisse passer la plupart des défauts met Pyrenex en difficulté, v2 se focalise la récupération des Charged Off (13 fois plus)

---

*Signé : Florentin FORTEA, FastIA, le 2026-12-08*
---

## Seuil

> À remplir au challenge seuil de M1-B2 (tâche 8, énoncé dans le README du
> repo M1-B2) : 5 lignes. Seuil retenu et pourquoi (coût 5:1), ce qu'il coûte
> en refus, ce qu'a donné le holdout, ce que l'accuracy cache ici.

…
