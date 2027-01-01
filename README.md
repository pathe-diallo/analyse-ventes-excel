# Analyse de ventes avec Excel 📊

Premier projet de ma formation **Data Analyst** (décembre 2026).
Objectif : analyser 20 ventes réalisées dans 3 communes bruxelloises (Bruxelles, Anderlecht, Forest) et en tirer des conclusions simples et vérifiables.

## Données

- **20 ventes**, 5 produits (Smartphone, Tablette, Casque audio, Montre connectée, Enceinte)
- Colonnes : `date`, `produit`, `ville`, `quantite`, `prix_unitaire`
- Données d'entraînement créées pour l'exercice

## Méthodes utilisées

- Colonne calculée **Total** (`= quantité × prix unitaire`)
- Statistiques de base : `SUM`, `AVERAGE`, `MAX`, `MIN`, `COUNT`
- Agrégations conditionnelles : `SUMIF`, `COUNTIF` (par ville, puis par fournisseur)
- **Tableaux croisés dynamiques** (PivotTable) : par ville, par produit, et croisement produit × ville
- **Graphique** en colonnes issu du tableau croisé
- Classification avec `IF` (grosse vente ≥ 500 €)
- Recherche de fournisseur avec `XLOOKUP` et références absolues (`$`)
- Mise en forme conditionnelle, filtres et tri
- Parts en pourcentage : `=SUMIF(...)/SUM(...)`

Chaque résultat a été vérifié par un contrôle de cohérence : la somme des parties doit égaler le total général.

## Résultats clés

| Indicateur | Résultat |
|---|---|
| Chiffre d'affaires total | **12 205 €** |
| Vente moyenne | 610,25 € |
| Plus grosse / plus petite vente | 1 996 € / 199 € |
| Bruxelles | 6 931 € (9 ventes, 57 % du total) |
| Anderlecht | 3 278 € (27 % du total) |
| Forest | 1 996 € (6 ventes, 16 % du total) |
| Produit n°1 : Smartphone | 5 988 € (49 % du total) |
| Grosses ventes (≥ 500 €) | 7 ventes sur 20, mais 7 731 € (63 % du total) |
| Fournisseur n°1 : TechMobile | 8 291 € (68 % du total) |

## Conclusions

1. **Bruxelles concentre l'activité** : plus de la moitié du chiffre d'affaires, avec 9 ventes sur 20.
2. **Le Smartphone porte le résultat** : presque 1 € sur 2 vient de ce seul produit.
3. **Peu de grosses ventes, beaucoup d'impact** : 35 % des ventes génèrent 63 % du chiffre d'affaires.
4. **Dépendance fournisseur** : TechMobile représente environ deux tiers du chiffre d'affaires — un point de vigilance si ce fournisseur fait défaut.

## Fichiers du projet

- `data-phase1-ventes-excel.csv` — données de départ
- `data-phase1-ventes-excel.xlsx` — analyse complète (formules, tableaux croisés, graphique)

## Suite de la formation

SQL → Power BI → Python → projet final avec portfolio. Chaque module donnera lieu à un nouveau dépôt.
