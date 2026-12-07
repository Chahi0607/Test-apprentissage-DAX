# Mesures DAX — contexte de filtre et intelligence temporelle (Power BI)

Projet **Power BI** d'apprentissage du langage **DAX**. Chaque mesure illustre une notion clé : itérateurs, `CALCULATE`, modification du contexte de filtre, intelligence temporelle et relations inactives. Les mesures sont placées côte à côte dans des tableaux, pour comparer leurs résultats et comprendre leurs différences.

![Page Filtre du rapport](docs/images/page-filtre.png)

---

## Sommaire

- [Données](#données)
- [Modèle](#modèle)
- [Le rapport en 3 pages](#le-rapport-en-3-pages)
- [Mesures DAX](#mesures-dax)
- [Ce que montrent les comparaisons](#ce-que-montrent-les-comparaisons)
- [Pistes d'amélioration](#pistes-damélioration)
- [Ouvrir le rapport](#ouvrir-le-rapport)

---

## Données

Le jeu de données est une version adaptée du **Financial Sample** de Microsoft (table `financials`).

| Élément | Contenu |
| --- | --- |
| Lignes | 1 225 ventes |
| Période | Commandes de novembre 2022 à mars 2025 |
| Dimensions | 5 secteurs, 5 pays, 6 produits, tranche de remise |
| Montants | Unités vendues, prix de vente, ventes brutes, remises, ventes nettes, coût des ventes, marge |
| Dates | Commande, livraison, échéance et paiement |
| CA total | Environ 210,4 millions |

## Modèle

```mermaid
erDiagram
    Calendrier ||--o{ financials : "Date = commandDate (active)"
    Calendrier ||..o{ financials : "Date = paymentDate (inactive)"
```

- `Calendrier` est une **table calculée en DAX**, générée avec `CALENDARAUTO()` :

```dax
Calendrier =
ADDCOLUMNS (
    CALENDARAUTO (),
    "Année", FORMAT ( [Date], "YYYY" ),
    "Mois", FORMAT ( [Date], "MMMM" ),
    "Année Trimestre", FORMAT ( [Date], "YYYY" ) & ".T" & FORMAT ( [Date], "Q" ),
    "Année mois", FORMAT ( [Date], "YYYY-MM" ),
    "numeroMois", FORMAT ( [Date], "MM" ),
    "numero semaine", WEEKNUM ( [Date] )
)
```

- La relation active relie le calendrier à la **date de commande**. Une seconde relation, inactive, le relie à la **date de paiement** : elle est activée à la demande avec `USERELATIONSHIP`.

## Le rapport en 3 pages

| Page | Contenu | Notions illustrées |
| --- | --- | --- |
| **CA** | Cartes CA, CA N-1 et CA cumulé ; tableau par pays ; tableau par année ; courbe du CA cumulé par mois et par année | Filtre simple ou `FILTER`, intelligence temporelle, cumul annuel |
| **Filtre** | Segments par année et par secteur ; CA par pays ; CA par secteur ; tableaux par secteur et par trimestre | `ALL`, `ALLSELECTED`, `KEEPFILTERS`, `VALUES`, ratios |
| **userelation** | CA à la commande et CA à l'encaissement, par année et par mois | Relation inactive avec `USERELATIONSHIP` |

## Mesures DAX

### Agrégations et itérateurs

```dax
CA = SUM ( financials[Sales] )

CA sumx = SUMX ( financials, financials[Sale Price] * financials[Units Sold] )

CA sumxdisc =
SUMX ( financials, financials[Sale Price] * financials[Units Sold] - financials[Discounts] )
```

`SUMX` calcule ligne par ligne, puis additionne : c'est nécessaire dès que le montant n'existe pas dans une colonne.

### Filtrer avec CALCULATE

```dax
CA USA bool = CALCULATE ( [CA], financials[Country] = "United States of America" )

CA USA Filter =
CALCULATE ( [CA], FILTER ( financials, financials[Country] = "United States of America" ) )
```

### Intelligence temporelle

```dax
CA N-1 = CALCULATE ( [CA], SAMEPERIODLASTYEAR ( financials[commandDate] ) )

CA N-1 correct = CALCULATE ( [CA], SAMEPERIODLASTYEAR ( Calendrier[Date] ) )

CA cumulé = CALCULATE ( [CA], DATESYTD ( Calendrier[Date] ) )
```

### Modifier le contexte de filtre

```dax
all = CALCULATE ( [CA], ALL ( financials ) )

all year = CALCULATE ( [CA], ALL ( financials ), VALUES ( Calendrier[Année] ) )

all trim = CALCULATE ( [CA], ALL ( financials ), VALUES ( Calendrier[Année Trimestre] ) )

CA perc trim année =
DIVIDE ( [CA], CALCULATE ( [CA], ALL ( Calendrier[Année Trimestre] ) ) )

2keepfiter =
CALCULATE ( [CA], KEEPFILTERS ( financials[Sector] IN { "Government", "Enterprise" } ) )

3 allselected(ratio) = DIVIDE ( [CA], CALCULATE ( [CA], ALLSELECTED ( financials ) ) )
```

### Relation inactive

```dax
CA payé = CALCULATE ( [CA], USERELATIONSHIP ( Calendrier[Date], financials[paymentDate] ) )
```

## Ce que montrent les comparaisons

| Comparaison | Enseignement |
| --- | --- |
| `CA USA bool` / `CA USA Filter` | Le filtre booléen remplace le filtre existant sur la colonne Pays. `FILTER` sur toute la table, lui, s'ajoute au contexte : dans un tableau par pays, seule la ligne États-Unis garde une valeur. |
| `CA N-1` / `CA N-1 correct` | Les fonctions de temps doivent porter sur une **table calendrier continue** et non sur la colonne de date de la table de faits, sinon le résultat est faux ou vide. |
| `all` / `all year` / `all trim` | `ALL` efface tous les filtres ; `VALUES` en remet un seul, ici l'année ou le trimestre. On obtient le total général, le total de l'année ou celui du trimestre. |
| `2keepfiter` | `KEEPFILTERS` croise le filtre de la mesure avec celui du visuel au lieu de le remplacer : seules les lignes Government et Enterprise gardent une valeur. |
| `3 allselected(ratio)` | `ALLSELECTED` respecte les segments choisis par l'utilisateur : la part de chaque secteur fait toujours 100 % au total, quelle que soit l'année sélectionnée. |
| `CA` / `CA payé` | Le même chiffre d'affaires, compté à la date de commande ou à la date d'encaissement : utile pour suivre la trésorerie. |

## Pistes d'amélioration

- **`CA perc trim année`** : la mesure retire le filtre sur le trimestre, mais aucune année ne reste filtrée dans le tableau. Elle renvoie donc la part du trimestre dans le **total général** (6,55 % pour 2022.T4) et non dans son année. Pour une part dans l'année : `CALCULATE ( [CA], ALLEXCEPT ( Calendrier, Calendrier[Année] ) )` au dénominateur.
- **`CA cumulé totalytd`** : la mesure est vide. On peut l'écrire `TOTALYTD ( [CA], Calendrier[Date] )`, équivalent de `CA cumulé`.
- **Colonne `retard`** : un `MAX` dans une colonne calculée renvoie la même valeur sur toutes les lignes, et `DATEDIFF` attend une unité. Pour le retard de paiement de chaque facture : `DATEDIFF ( financials[dueDate], financials[paymentDate], DAY )`.
- **Calendrier** : marquer `Calendrier` comme table de dates, puis désactiver la date et l'heure automatiques de Power BI.

## Ouvrir le rapport

Le fichier `dax_mesures.pbix` s'ouvre avec [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (gratuit, Windows). Les données sont incluses dans le fichier.

---

## Auteure

**Chahidath BOUKARI** — modèle de données, mesures DAX et rapport.
