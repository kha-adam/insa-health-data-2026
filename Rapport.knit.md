---
title: "Risque de maladies cardiovasculaires"
author: 
  - name: "KHALLOUFI Adam"
  - name: "Peransin Lorène"
date: "2026-12-05"
bibliography: exbiblio.bib
format: 
  html:
    toc: TRUE
    toc_depth: 2
    number-sections: true
    header-includes:
    - \usepackage{color}
    - \newcommand{\X}{\mathbf{X}}
execute: 
  warning: false
  message: false
---


::: {.cell}

:::


\vspace{1cm}

# Introduction

Nous introduisons les données après avoir fini:)

Quelques trucs à garder pour la fin
  + ajouter une table des matières avec l'option `toc` 
  + ajouter des macro Latex dans `header-includes`
  + ajouter une bibliographie avec `bibliography:`
  + ...
- Vous pouvez mettre du code R dans des chunks R et jouer sur les options comme
  + `#| echo: false` pour ne pas afficher le code dans le rapport
  + `#| eval: false` pour ne pas l'évaluer dans le rapport
  + `#| fig-height:` , `#| fig-width:` , ... pour maitriser la taille des figures
  + `#| fig-cap:` pour mettre une légende aux figures 
  + `#| message: false` pour ne pas afficher les messages de R
  + `#| warning: false` pour ne pas afficher les warnings de R
  + ...
  
Vous pouvez appliquer des options permanentes aux chunks en les ajoutant dans l'en-tête dans la partie `execute:`
  
- Vous pouvez mettre des formules mathématiques Latex entre `$...$`. On peut aussi utiliser `\begin{equation} .... \end{equation}`, ...

- Références croisées : 
Pour citer une Figure, une table, ... dans le texte, il faut préciser l'option `#| label: ` et dans le texte utiliser `@ ...` avec `fig-` pour une figure, `tbl-` pour une table. Un exemple pour chaque est donné dans la suite de ce document. Surtout, ne pas écrire des phrases du type "d'après la figure ci-dessous" !

# Etude du risque de développement de maladies cardiovasculaires

## Récupération des données 

*On va ici utiliser le jeu de données proposé pour le projet qui propose des données de différents patients afin d'analyser le risque de développement de maladies cardiovasculaires.* 


::: {#tbl-tabiris .cell tbl-cap='Un overview du jeu de données'}
::: {.cell-output .cell-output-stdout}

```
      Age           Gender       Height_cm          BMI         Systolic_BP   
 Min.   :25.00   Female:1213   Min.   :139.8   Min.   :17.70   Min.   :108.0  
 1st Qu.:45.00   Male  :1359   1st Qu.:160.1   1st Qu.:24.80   1st Qu.:127.0  
 Median :52.00                 Median :165.8   Median :27.10   Median :135.0  
 Mean   :53.96                 Mean   :166.2   Mean   :27.68   Mean   :135.5  
 3rd Qu.:63.00                 3rd Qu.:172.3   3rd Qu.:30.20   3rd Qu.:144.0  
 Max.   :85.00                 Max.   :192.5   Max.   :42.20   Max.   :165.0  
  Diastolic_BP    Cholesterol_LDL Cholesterol_HDL Fasting_Blood_Sugar
 Min.   : 66.00   Min.   : 97.0   Min.   :25      Min.   : 63.00     
 1st Qu.: 85.00   1st Qu.:129.0   1st Qu.:39      1st Qu.: 91.00     
 Median : 90.00   Median :139.0   Median :43      Median : 99.00     
 Mean   : 90.82   Mean   :140.2   Mean   :43      Mean   : 99.98     
 3rd Qu.: 97.00   3rd Qu.:152.0   3rd Qu.:47      3rd Qu.:108.00     
 Max.   :116.00   Max.   :192.0   Max.   :61      Max.   :149.00     
 Physical_Activity_Level Family_History Heart_Disease_Risk
 Zero : 522              No :2176       No :1355          
 One  :1034              Yes: 396       Yes:1217          
 Two  : 765                                               
 Three: 251                                               
                                                          
                                                          
```


:::
:::





(Description du jeu de données au global ici)


Les données sont composées de 2572 individus, de 12 variables quantitatives et de 3 variables qualitatives *Gender*, *Family_History* et *Heart_Disease_Risk*. Dans la suite, nous notons $Y$ la variable *Species* et $\X$ la matrice composée des 4 autres variables

$$
\textcolor{blue}{\X=\left(X_{ij}\right)_{i\in\{1,\ldots,150\},\ j\in\{1,\ldots,4\}}}.
$$

## Statistiques descriptives

Nous faisons ici quelques statistiques descriptives pour prendre en main les données. 

### Les 3 variables qualitatives 

Nous commençons par la variable *Species* (vecteur $Y$) qui est une variable qualitative. La @fig-species nous permet de contrôler que nous avons bien $50$ individus par espèce. 


::: {.cell}
::: {.cell-output-display}
![Barplot de la variable Species](Rapport_files/figure-html/fig-species-1.png){#fig-species-1 width=672}
:::

::: {.cell-output-display}
![Barplot de la variable Species](Rapport_files/figure-html/fig-species-2.png){#fig-species-2 width=672}
:::

::: {.cell-output-display}
![Barplot de la variable Species](Rapport_files/figure-html/fig-species-3.png){#fig-species-3 width=672}
:::
:::


### Les 12 variables quantitatives

Nous nous intéressons maintenant aux 4 variables quantitatives (matrice $X$). La @fig-corrplot  montre les corrélations entre les 4 variables. On peut remarquer que la largeur et la longuer des pétales sont fortement corrélées positivement, ce n'est pas le cas pour les sépales. 


::: {.cell}
::: {.cell-output-display}
![Matrice des corrélations entre les 4 variables quantitatives](Rapport_files/figure-html/fig-corrplot-1.png){#fig-corrplot width=672}
:::
:::


A l'aide de la librairie `FactoMineR`, on met en place une ACP. On représente en @fig-ACP les individus projetés sur le premier plan factoriel, la couleur correspondant à l'espèce ainsi que les corrélations des variables quantitatives initiales avec les deux premières composantes principales. 



::: {#fig-ACP .cell layout-ncol="2"}

```{.r .cell-code}
respca=PCA(iris,quali.sup=5,graph=F)
fviz_pca_ind(respca,label="none",habillage=5)+
  theme(legend.position="bottom")
fviz_pca_var(respca) 
```

::: {.cell-output-display}
![Projection des individus dans le premier plan factoriel](Rapport_files/figure-html/fig-ACP-1.png){#fig-ACP-1 width=672}
:::

::: {.cell-output-display}
![Corrélation entre les variables et les deux premières composantes principales](Rapport_files/figure-html/fig-ACP-2.png){#fig-ACP-2 width=672}
:::

Résultats de l'ACP
:::


On peut remarquer que les *Setosa* se distinguent des deux autres espèces principalement par la largeur de leur sépales. On peut appuyer ce point à l'aide de la @fig-violin.


::: {.cell}
::: {.cell-output-display}
![Violin plots de la largeur des sépales pour chaque espèce](Rapport_files/figure-html/fig-violin-1.png){#fig-violin width=672}
:::
:::


## Analyse en composantes principales
## Clusturing
# References


