# Projet ASTER-CASE2-CCR — Analyse quantitative et audit des données

## 1. Objectif
Vérification indépendante, contrôle qualité et synthèse comparative des mesures d'immunohistochimie (IHC), d'immunofluorescence (IF) et de viabilité cellulaire entre les laboratoires **Northbridge**, **Westhaven** et nos mesures indépendantes sous Fiji (**Independent**).

## 2. Contrôle qualité des données (`measurements_raw.csv`)
Sur 34 lignes initiales, **4 entrées invalides ont été retirées** (30 conservées) :
- **2 doublons exacts**
- **1 valeur manquante (`NaN`)**
- **1 valeur physiquement impossible** : `Westhaven` – `IHC_TRT_03.tif` – `dab_area_pct = 140.0 %` (un pourcentage ne peut pas dépasser 100 %).

Les 16 mesures indépendantes (`fiji_results.csv`) ne contiennent aucune valeur manquante. L'ensemble intégré (`results/comparison_all.csv`) regroupe **46 lignes**.

## 3. Résultats clés

### Immunohistochimie (`dab_area_pct`)
- Synthèse complète : `results/ihc_summary.csv`
- Graphique comparatif : `results/figures/ihc_comparison.png`

### Immunofluorescence (`mean_red`)
- **Independent** et **Westhaven** concordent exactement : `Negative = 1.58`, `Positive = 64.04`, `Treated = 28.81` (réduction brute : **55.01 %**, réduction nette : **56.4 %**).
- **Anomalie chez Northbridge** : valeur strictement identique (**`25.99`**) sur les trois conditions (`Negative`, `Positive`, `Treated`), indiquant une erreur probable de mesure ou d'export (réduction brute = `0.00 %`, réduction nette = `NaN`).

### Comptage et viabilité apparente
Formule utilisée : `viability_pct = (live_count / (live_count + dead_count)) * 100`
- **Independent** : 94.62 % (Before) → 52.78 % (After)
- **Northbridge** : 91.23 % (Before) → 50.91 % (After)
- **Westhaven** : 92.48 % (Before) → 64.29 % (After)
- Synthèse et graphique : `results/viability_summary.csv` et `results/figures/viability_comparison.png`

## 4. Interprétation et discussion

### Effet biologique global du traitement
- **Immunofluorescence (IF)** : La forte diminution du signal `mean_red` entre `Positive` (`64.04`) et `Treated` (`28.81`), observée de manière identique par **Independent** et **Westhaven**, indique une baisse marquée de l'intensité du marquage (**−55.01 %** en brut, **−56.4 %** après soustraction du bruit de fond `Negative = 1.58`). Cela suggère une réduction nette de l'expression ou de la présence de la cible sous traitement.
- **Immunohistochimie (IHC)** : Les trois jeux de données permettent de comparer la surface marquée (`dab_area_pct`) entre les témoins (`Negative`, `Positive`) et le groupe `Treated`. La cohérence globale confirme les observations en IF, sous réserve de l'exclusion de la valeur aberrante de Westhaven.
- **Viabilité cellulaire apparente** : Avant traitement (`Before`), la viabilité est élevée et homogène dans les trois laboratoires (> 91 %). Après traitement (`After`), elle chute nettement partout (52.78 %, 50.91 %, 64.29 %), traduisant un effet cytotoxique ou antiprolifératif apparent important.

### Reproductibilité et anomalies d'audit
- **Concordance** : Nos mesures indépendantes sous Fiji (`Independent`) confirment celles de `Westhaven` en IF et s'alignent sur la tendance de viabilité des deux autres laboratoires.
- **Anomalie IHC (`Westhaven`)** : L'entrée `IHC_TRT_03.tif = 140.0 %` est physiquement impossible. Son retrait du jeu nettoyé (`results/measurements_clean.csv`) évite de surestimer artificiellement la moyenne `Treated`.
- **Anomalie IF (`Northbridge`)** : L'intensité `mean_red` figée à `25.99` sur les trois conditions est inexploitable et doit être vérifiée à partir des images sources.

### Limites
Les analyses reposent sur un nombre limité d'images, ce qui invite à interpréter les pourcentages comme des **indicateurs descriptifs** et non comme des tests statistiques définitifs.

## 5. Conclusion
Après nettoyage des données invalides et identification des biais de mesure, les résultats exploitables montrent de façon cohérente une **diminution du signal fluorescent** et une **baisse marquée de la viabilité apparente** après traitement.

## 6. Structure des livrables
- `analysis_starter.ipynb` : notebook Colab exécuté avec toutes les sorties
- `results/measurements_clean.csv` : données nettoyées
- `results/comparison_all.csv` : jeu de données intégré (Northbridge, Westhaven, Independent)
- `results/ihc_summary.csv` & `results/figures/ihc_comparison.png`
- `results/viability_summary.csv` & `results/figures/viability_comparison.png`
Entre les deux laboratoires externes, **Westhaven apparaît globalement plus fiable que Northbridge** : ses mesures d'immunofluorescence concordent exactement avec notre vérification indépendante (`Independent`), et sa seule anomalie (`IHC_TRT_03.tif = 140.0 %`) est une erreur ponctuelle facilement détectable et corrigée. À l'inverse, l'anomalie de `Northbridge` en immunofluorescence (valeur figée à `25.99` sur les trois conditions) est systématique et rend ce jeu de données inexploitable sans nouvelle mesure à partir des images brutes.
