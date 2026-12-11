# Les déterminants socio-économiques de la délinquance en France

Projet réalisé dans le cadre du Master 2 Ingénierie des Risques Économiques et Financiers (Université de Bordeaux).

**Question :** qu'est-ce qui explique les écarts de délinquance entre départements français ? La violence suit-elle des facteurs économiques et territoriaux mesurables, ou échappe-t-elle aux statistiques ?

## Données

Base construite à partir de sources publiques, à l'échelle des 96 départements de France métropolitaine, pour l'année 2020 :

- **Délinquance enregistrée** (SSMSI, data.gouv.fr) : homicides, violences physiques et sexuelles, vols, cambriolages, dégradations… en taux pour 1 000 habitants ;
- **Indicateurs socio-économiques** (INSEE, ministère de l'Éducation nationale) : densité, chômage, pauvreté, niveau de vie médian, part de non-diplômés, difficultés de lecture, structure par âge, immigration.

Le détail des variables et les liens vers les sources sont en début de notebook.

Les fichiers de données ne sont pas inclus dans ce dépôt. Les résultats restent lisibles directement dans le notebook. Pour le relancer, téléchargez les fichiers ci-dessous et placez-les dans un dossier `DATA_PROJET/` :

| Fichier | Contenu | Source |
|---|---|---|
| `donnee-dep-data.gouv-2024-geographie2025-produit-le2025-06-04.csv` | délinquance enregistrée par département | [data.gouv.fr (SSMSI)](https://www.data.gouv.fr/datasets/bases-statistiques-communale-departementale-et-regionale-de-la-delinquance-enregistree-par-la-police-et-la-gendarmerie-nationales/) |
| `ECRT2021-F12.xlsx` | taux de chômage | [INSEE](https://www.insee.fr/fr/statistiques/5391982?sommaire=5392045) |
| `FET2021-6 (1).xlsx` | jeunes non diplômés | [INSEE](https://www.insee.fr/fr/statistiques/5020064?sommaire=5040030) |
| `FPORSOC21-F41.xlsx` | densité, part des moins de 25 ans | [INSEE](https://www.insee.fr/fr/statistiques/5544529?sommaire=5435421) |
| `IMMFRA23-F30.xlsx` | immigrés et descendants d'immigrés | [INSEE](https://www.insee.fr/fr/statistiques/6793282?sommaire=6793391) |
| `ni-21-27-donn-es-89912 (2).xlsx` | difficultés de lecture (JDC 2020) | [Éducation nationale](https://www.education.gouv.fr/journee-defense-et-citoyennete-2020-pres-d-un-jeune-francais-sur-dix-en-difficulte-de-lecture-323603) |
| `departements-france.csv` | codes et noms des départements | table de correspondance départements / régions |

Le niveau de vie médian et le taux de pauvreté sont lus directement sur le [site de l'INSEE](https://www.insee.fr/fr/statistiques/6692414?sommaire=6692394).

## Méthode

1. **Collecte et nettoyage** : harmonisation de huit fichiers (CSV, Excel), codes départementaux, formats numériques, fusion en une base unique de 30 variables.
2. **Corrélations de Spearman et classification hiérarchique** (méthode de Ward) : les variables se regroupent en trois familles de délinquance.
3. **Régressions linéaires (OLS)** par famille, avec sélection pas à pas des variables et transformation logarithmique de la densité. Des indices composites sont construits quand les infractions sont de même nature et d'échelle comparable.
4. **Visualisation** : prédictions contre valeurs observées et cartes interactives par département.

## Résultats

| Famille | Variable expliquée | Variables retenues | R² |
|---|---|---|---|
| Vols et urbanisation | total des vols | densité (log), taux de pauvreté | **0,62** |
| Tensions urbaines | indice composite (dégradations, violences physiques) | densité (log), part de non-diplômés | **0,62** |
| Crimes graves | violences sexuelles | densité (log), non-diplômés, descendants d'immigrés | 0,28 |
| Crimes graves | homicides | taux de chômage | 0,18 |

- La **densité de population** est le premier facteur de la délinquance du quotidien : doubler la densité est associé à environ 3,9 vols de plus pour 1 000 habitants.
- Le **déficit de diplôme** pèse davantage que la pauvreté sur les tensions urbaines, alors que la **pauvreté** pèse sur les atteintes aux biens.
- Les **crimes les plus graves** restent largement imprévisibles à l'échelle départementale (environ 80 % de variance inexpliquée).

**Limites :** 96 observations, données d'une seule année, corrélations et non causalité, délinquance *enregistrée* (dépend du dépôt de plainte).

## Structure du dépôt

```
determinants_violence.ipynb   notebook principal
requirements.txt              bibliothèques Python
```

## Lancer le projet

```bash
pip install -r requirements.txt   # puis placer les données dans DATA_PROJET/
jupyter notebook determinants_violence.ipynb
```

Les graphiques de la partie 6 sont interactifs (ipywidgets, Plotly, Folium) et ne s'affichent pas sur GitHub : exécutez le notebook pour les voir.

## Outils

Python · pandas · statsmodels · seaborn · Plotly · Folium · ipywidgets

## Auteurs

Louis Ricci
