# Chronologie de la règle APTA

Ce fichier sert de preuve que la règle de décision a été figée avant l'évaluation de confirmation.

| Date | Étape | Jeux de données utilisés |
|---|---|---|
| Rév. 1–2 (2026) | APTA v3 (Adaptive APTA, repli sur la log-loss) | NHANES 2005–18 (dév.) ; NHANES 2021–23, NHIS 2019+2022, NHIS 2025, KNHANES 2022, KNHANES 2024 |
| Rév. 3 (déc. 2026) | APTA hybride (rétention si p ≥ 0,05 au test global du closed testing) ; partition redessinée à chaque répétition (v5) | mêmes jeux |
| 28/12/2026 | Quatre nouveaux rapports : test de rétention insensible à un décalage d'intercept seul ; plis non groupés par PSU ; règle révisée sur les jeux qui l'évaluent | — |
| 28/12/2026 | **Règle APTA v6 figée** : rétention par équivalence (TOST, IC à 90 %), sélection par probabilité de conformité ≥ 0,80 (bootstrap des PSU, 60 tirages), plis par PSU, « collecter plus ». Testée seulement sur données simulées. | aucun accès à KNHANES 2018 ni 2020 |
| après le 28/12/2026 | Exécution unique de v6 sur Kaggle : évaluation de confirmation | KNHANES 2018, KNHANES 2020 (jamais utilisés auparavant) |

## Empreintes SHA-256 du code figé

- `obesite_depression_kaggle_v6.py` : `30bdde31c7eb3129317b715304bfbce0600174a16a405bde519a87e79fe62266`
- `obesite_depression_kaggle_v6.ipynb` : `46f19b238522833dfd3d6bd5cad13f6fddefa54e3251e9db293d1695b82159d2`

Le notebook écrit aussi l'empreinte des fonctions de décision (`rule_v6_sha256`) dans `run_info.json`.

## Paramètres prédéfinis

- Marges : |CITL| ≤ 0,10 ; pente 0,8–1,2 ; ICI ≤ 0,02 ; ΔNB à 10 % ≥ −0,001.
- Équivalence : IC à 90 % (bootstrap des PSU).
- Probabilité de conformité requise : 0,80.
- Événements minimaux : 20.
- AUC plancher : 0,60.
- Sensibilités : P = 0,70 et 0,90 ; seuils stricts et lâches combinés ; e_min = 10, 30 et 50.

Les cinq jeux déjà utilisés deviennent la **phase de développement** de la règle, dont les résultats sont exploratoires. KNHANES 2018 et 2020 forment la **phase de confirmation**.

## À faire par l'autrice

Déposer ce fichier et les deux fichiers de code sur Zenodo **avant** de lancer v6. Le DOI horodaté fait alors foi.
