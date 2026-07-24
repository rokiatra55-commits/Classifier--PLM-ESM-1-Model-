# Classifier--PLM-ESM-1-Model-
# Prédiction de mutations délétères par fine-tuning d'ESM-1b

Ce projet constitue un dataset de variants missense à partir de ClinVar et
gnomAD, puis fine-tune le modèle de langage protéique ESM-1b (Rives et al.,
2021, PNAS) pour classifier une mutation ponctuelle comme délétère ou non.

## Pipeline

```
data/fetch_dataset.py   -> constitue mutation_dataset.csv (1000 variants équilibrés)
model/finetune_esm.py   -> fine-tuning ESM-1b + tête de classification
```

## 1. Constitution du dataset

- **Classe "délétère" (label=1, n=500)** : variants missense avec statut
  clinique "Pathogenic"/"Likely pathogenic" dans ClinVar.
- **Classe "non délétère" (label=0, n=500)** : variants missense fréquents
  dans la population générale (AF > 1%) issus de gnomAD — un variant courant
  dans la population est très rarement fortement délétère.
- Les séquences protéiques de référence proviennent d'UniProt (isoforme
  canonique, reviewed/Swiss-Prot).
- La mutation est appliquée programmatiquement à la position indiquée, avec
  vérification que l'acide aminé de référence correspond bien à la séquence
  UniProt (les variants incohérents, dus à des différences d'isoformes, sont
  écartés).

```bash
pip install -r requirements.txt
python data/fetch_dataset.py
```

## 2. Fine-tuning ESM-1b

Deux modes disponibles :

- `linear_probe` (par défaut) : ESM-1b gelé, seule une petite tête MLP est
  entraînée sur l'embedding du résidu muté. Rapide, peu de risque de
  sur-apprentissage sur un dataset de 1000 exemples.
- `finetune` : les 2 dernières couches transformer d'ESM sont dégelées en
  plus de la tête, pour un fine-tuning plus poussé.

L'embedding utilisé pour la classification est celui du **token
correspondant à la position mutée** (et non un pooling moyen de toute la
séquence), car c'est la représentation contextuelle à cette position qui
porte le signal le plus pertinent pour juger de l'impact de la mutation.

```bash
python model/finetune_esm.py --mode linear_probe --epochs 15
```

## Limites connues

- Dataset de taille modeste (1000 exemples) : risque de sur-apprentissage,
  d'où le choix par défaut du mode `linear_probe`.
- Le déséquilibre biologique classique (variants ClinVar souvent mieux
  étudiés dans certains gènes que d'autres) peut introduire un biais de
  sélection sur les gènes représentés.
- Pas de séparation stricte par gène entre train/test dans cette première
  version : deux mutations du même gène peuvent se retrouver de part et
  d'autre du split, ce qui peut légèrement surestimer la performance en
  généralisation (à corriger avec un split par gène pour une évaluation plus
  rigoureuse).

## Références

- Rives et al., 2021, *Biological structure and function emerge from scaling
  unsupervised learning to 250 million protein sequences*, PNAS.
- ClinVar : https://www.ncbi.nlm.nih.gov/clinvar/
- gnomAD : https://gnomad.broadinstitute.org/
