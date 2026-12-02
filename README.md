# FOODIF.PTML · fermentation predictor (web)

Web tool that predicts whether a **food matrix (FM)** and a **microorganism strain (MO)** form a successful fermentation pair, under a given temperature and growth medium. It was developed for the Speedy Ferm Hub consortium on top of the FOODIF.PTML models (perturbation-theory machine learning on ChEMBL-based food and strain data).

**Use it online:** https://reki011.github.io/foodif-ptml-web/

This repository contains only the built web page. The source code, training scripts and data are not published.

## What it does

- Choose a food (and its preparation) and a strain, a temperature and a growth medium; the page returns the predicted outcome, a probability-like score and a chart of what pushes the prediction.
- Scan modes: one food against all strains, one strain against all foods, or all preparations of a food.
- Foods and strains that are not in the database can be entered by hand.
- Each prediction carries a **reliability box**: *normal* when every input comes from the model's training data, *approximate* when some inputs had to be estimated (listed in the box).
- Every field shows the database it comes from (FOODB, FCDB, CLAUDE, FLVNET, EFSA, Calc, baseline-database, PubChem).

## The model

Random forest (50 trees, minimum 20 cases per leaf, balanced classes) running entirely in the browser. It was trained on 75,000 food-strain cases and validated on 25,000 unseen cases with 86 inputs: temperature, content-weighted LogP and PSA, 18 growth-medium indicators, the reference function f(hlk) and 64 perturbation operators.

| Validation (25,000 unseen cases) | Value |
|---|---|
| Sensitivity | 98.4 % |
| Specificity | 99.0 % |
| AUC | 0.999 |

The lists of foods and strains were expanded without retraining the model: 8,159 foods and 2,557 strains in total, with PSA and LogP of the added compounds computed from PubChem. Added entries are approximate and flagged as such.

## How far the numbers can be trusted

The validation above uses cases similar to the training ones. A leave-group-out evaluation (whole foods, species, food categories or organism types removed from training) shows that performance drops for new groups:

| Held out | Sensitivity | Specificity | AUC |
|---|---|---|---|
| random pairs | 96.2 % | 99.1 % | 0.999 |
| new foods | 73.0 % | 99.1 % | 0.971 |
| new species | 93.9 % | 99.3 % | 0.977 |
| new food category | 0.0 % | 100 % | 0.415 |
| new organism type | 0.4 % | 99.7 % | 0.108 |

Most positive cases in the training data are yeast × fruit pairs, so predictions for bacteria, filamentous fungi and non-fruit foods are only indicative. The predictor is a screening aid, not a replacement for laboratory validation.

## Authors

**Iker Zurutuza Basauri**, **Sonia Arrasate Gil**, **Humberto González Díaz** and **Andrea Ruiz Escudero**.
Euskal Herriko Unibertsitatea (EHU), Dept. Org. Inorg. Chem. / Biofisika Inst.
Contact: humberto.gonzalezdiaz@ehu.eus · iker.zurutuza@ehu.eus

## Rights

© The authors. All rights reserved. The page may be used online for research and evaluation; copying, redistributing or reusing its code or models requires written permission from the authors. Please cite the authors and this page if you use its results.
