# Etudes sur certaines Facteurs expliquants le taux de chomage annuel moyen en France
# Introduction

Dans le cadre du cours d'Économétrie, nous devons mener une étude sur un sujet socio-économique de notre choix.
Celui-ci s'est porté sur le **taux de chômage annuel moyen**, sujet national d'importance pour l'opinion publique comme pour les autorités locales.
Stable depuis 3 décennies à un taux élevé (8%), il est disparate sur des strates géographiques plus fines dû aux spécificités propres à chacun des territoires.

Nous nous interrogeons donc sur **les déterminants qui expliquent les écarts de taux de chômage annuel moyen entre les zones d'emplois de France métropolitaine en 2024**.
Par exemple, qu'est-ce qui explique le fait que la zone d'emploi d'Alès-le-Vigan présente un taux de chômage annuel moyen de 11.8% en 2024, tandis qu'une zone d'emploi frontalière comme celle de Mende est à 4.7% ?
Quelles sont les phénomènes sociaux-économiques qui traduisent ces écarts entre territoires ?
Au départ, nous nous intéressions surtout au chômage des 15-24 ans, mais ne trouvant pas de données récentes (2024) sur ce sujet pour les zones d'emplois, nous l'avons délaissé.

Pour répondre à cette problématique, nous avons sélectionnées 8 variables explicatives que nous supposons exercer une influence :

-   **le nombre d'unités légales créées [2024]** --\> Nous partons du fait que le marché de travail est concurrentiel entre les demandeurs d'emplois.
    Ainsi, si peu d'entreprises sont créent dans une zone d'emploi, il y a donc logiquement moins d'emplois créent, et ainsi moins d'opportunités pour sortir du chômage.

-   **la part des emplois non-salariés dans le nombre d'emplois au lieu de travail [2022]** --\> Nous partons du principe que des emplois non-salariés (travailleurs indépendants) impliquent un statut précaire.
    Ainsi, une forte proportion dans une zone d'emploi pourrait impliquer une part plus importante de travailleurs précaires ayant donc une plus forte chance de se retrouver au chômage

-   **la part des personnes dont le diplôme le plus élevé est un diplôme du supérieur / la part des personnes dont le diplôme le plus élevé est le BEP, le CAP, ou le bac / la part des personnes qui n'ont pas de diplôme ou dont le diplôme le plus élevé est le brevet [...] dans la population non scolarisée de 15 ans ou plus [2022]** --\> D'après *"L'essentiel sur ... le chômage" de l'INSEE* [<https://www.insee.fr/fr/statistiques/4805248#figure2_radio3>] : "Le taux de chômage est plus élevé pour les moins diplômés. En 2024, il atteint 13,8 % pour les actifs ayant au plus le brevet des collèges, contre 5,0 % pour ceux diplômés du supérieur. Il se situe à un niveau intermédiaire pour les titulaires d'un BEP ou CAP (7,3 %) ou du baccalauréat (8,9 %).".
    Ainsi, si un territoire présente une part des personnes dont le diplôme le plus élevé est issue du supérieur plus importante qu'un autre, nous émettons l'hypothèse que le taux de chômage serait donc plus faible, et inversement pour les autres niveaux de diplôme.

-   **part des effectifs salariés du secteur primaire [2023]** / **part des effectifs salariés du secteur secondaire [2023]** --\> Nous prenons en considération que ces secteurs ont été impactés par des changements structurels (industrialisation et augmentation de la productivité, réduction des exploitations agricoles et concurrebce accrue sur le marché européen et mondial / délocalisations et fermetures d'usines).
    Ainsi, le nombre d'emplois dans ces secteurs est limité (le nombre d'emplois à baissé d'après l'INSEE [voir figure 1 de l'article Professions et secteurs d'activité]), admettant une concurrence dure entre les demandeurs d'emplois, notamment dans les territoires où la proportion de personnes peu diplômées est élevée.
    Ainsi, si cette proportion est élevée par rapport à d'autres, nous émettons l'hypothèse que le taux de chômage est plus élevé.

-   **La zone d'emploi présente-t-elle une proportion d'entreprises de plus de 10 salariés supérieure à la moyenne nationale ? [2023]** --\> Nous émettons l'hypothèse que, si une zone d'emploi présente une proportion d'entreprises de plus de 10 salariés supérieure à la moyenne nationale (18.1%), celle-ci implique donc d'avoir une quantité importante de grandes entreprises.
    Nous partons du principe que plus une entreprise est grande, plus elle est à même de créer de l'emploi.

Nous avions envisagé d'autres variables explicatives, comme la part des apprentis de 16-25 ans (*"L'essentiel sur ... le chômage" de l'INSEE*, indiquant que "quel que soit l'âge, l'ancienneté sur le marché du travail est un déterminant essentiel de l'accès à l'emploi.", et l'apprentissage est gage d'expérience), mais le choix de nous concentrer sur les zones d'emplois nous limitait dans notre sélection de variables.
Nous nous sommes aussi intéressés aux défaillances d'entreprises ou aux plans sociaux, mais nous n'avons pas trouvés de données à cette strate géographique.

Cette étude sur les facteurs explicatifs des écarts de taux de chômage annuel moyen entre les zones d'emplois de France métropolitaine suit la structure suivante : Dans un premier temps, nous expliciteront le cadre méthodologique.
Dans un second temps, nous réaliserons une analyse des données, à la fois pour préparer le jeu de données (valeurs manquantes, fusions des variables) mais aussi pour produire des statistiques descriptives et ainsi émettre quelques hypothèses sur la qualité des modèles que nous produirons.
Dans un troisième temps, nous produirons nos modèles, en portant une analyse sur leurs résultats et l'identification de leur robustesse.
Dans un dernier temps, nous conclurons sur l'étude que nous avons réalisée (limites de la modélisation).

# Cadre méthodologique

Afin de déterminer les facteurs explicatifs des écarts de taux de chômage annuel moyen entre les zones d'emplois, nous nous en tenons seulement au cadre des modèles de **R**égression **L**inéaire **M**ultiple.
Pour être plus précis, nous cadrons cette étude sur une régression linéaire (mais gardons la porte ouverte pour d'autres spécifications comme le logarithme) avec la méthode d'estimation des **M**oindres **C**arrés **O**rdinaires.
Nous disposons de 8 variables explicatives et d'1 variable à expliquer.
Sous écriture matricielle, nous avons $Y = X\beta + \varepsilon$.
Sous écriture analytique, nous avons l'équation principale suivante : $Taux.de.chômage_i = \beta_0 + \beta_1 Nb.Crea.ent.2024_{i} + \beta_2 P.popu.sup.2022_{i}$ $+ \beta_3 P.popu.CAP.bac.2022_{i}  + \beta_4 P.eff.secondaire.2023_{i} + \beta X + \varepsilon_i$ (avec $X$ la matrice contenant les 4 variables restantes et $\beta$ la matrice des coefficients du modèle des 4 variables restantes) Pour assurer la fiabilité des tests d'hypothèses, la RLM s'inscrit sous le cadre des hypothèses sur les résidus qui suivent :

-   Résidus centrés
-   Résidus de variance égales (**homoscédasticité**)
-   Résidus décorrélés
-   Résidus suivants une loi normale de moyenne nulle et de variance égale à $\sigma^2I_n$

# **Analyse des données**

Avant de commencer la modélisation, une phase préparatoire dois être menée.
Celle-ci implique la préparation du jeu de données : de la sélection des individus à la préparation des variables.
Elle implique surtout une analyse descriptive (univariée et bivariée) des variables, afin d'émettre des premières hypothèses sur la qualité de nos données : présence de valeurs extrêmes qui biaisent le modèle, multicolinéarité qui fausse les tests d'hypothèses, etc...

```{r include = FALSE}
## Installation des librairies
library(tidyverse)
library(viridis)
library(GGally)
library(pastecs)
library(ggplot2)
library(gridExtra)
library(stargazer)
library(corrplot)
library(car)
library(MASS)
library(olsrr)
library(lmtest)
library(grid)
library(gridExtra)

### Définition du répertoire de travail
getwd()
setwd(dirname(rstudioapi::getActiveDocumentContext()$path))
```

## Cadre des données

Notre étude porte sur le **taux de chômage annuel moyen pour l'année 2024 en France métropolitaine**.
Nous excluons de l'analyse les **D**épartements et **R**égions d'**O**utre-**M**er car ces territoires présentent des dynamiques distinctes de la France métropolitaine (ces territoires présentent un taux de chômage parmi les plus élevés de France, et leur éloignement géographique et leur insularité implique des dynamiques distinctes).
Nos données sont découpées en **287 zones d'emplois 2020** (306 en comptant celles des DROM).
D'après l'INSEE, une zone d'emploi est "un espace géographique à l'intérieur duquel la plupart des actifs résident et travaillent, et dans lequel les établissements peuvent trouver l'essentiel de la main d'oeuvre nécessaire pour occuper les emplois offerts."[<https://www.insee.fr/fr/information/4652957>].
Autrement dit, c'est un découpage géographique a privilégier pour les études portant sur le marché du travail, dont la diffusion des taux de chômage.
En comparaison au découpage par département, il permet une analyse plus fine, en prenant mieux en compte les différences entre zones urbaines et zones rurales.

Initialement, notre jeu de données comporte 19 variables, dont la variable à expliquer.
Après préparation des variables, notre jeu de données comportera **8 variables explicatives** (et la variable à expliquer), dont vous pouvez en prendre connaissance dans le tableau suivant :

| Code de la série | Définition | Unité | Source |
|:----------------|:--------------------|:---------------:|----------------:|
| Taux_cho_annu_moy_2024 | Taux de chômage annuel moyen [2024] | En % de la population totale | Statistiques Locales de l'INSEE |
| Nb_Crea_ent_2024 | Nombre d'unités légales du répertoire Sirene qui enregistrent un début d'activité (immatriculation ou redémarrage) au cours de l'année [2024] | En nombre d'unités légales | Statistiques Locales de l'INSEE |
| P_emplois_nn_sal_LT_2022 | Part des emplois non_salariés[2022] | En % du total des emplois au Lieu de Travail | Statistiques Locales de l'INSEE |
| P_etab10sal_supmoynatio_2023 | La zone d'emploi présente-t-elle une proportion d'entreprises de plus de 10 salariés supérieure à la moyenne nationale (18.1%) ? [2023] | 1 si supérieur à la moyenne nationale, 0 sinon | Transformation d'une variable des Statistiques Locales de l'INSEE |
| P_popu_sup_2022 | Part des personnes dont le diplôme le plus élevé est un diplôme du supérieur [2022] | En % de la population non scolarisée de 15 ans ou plus | Transformation de variables des Statistiques Locales de l'INSEE |
| P_popu_CAP_bac_2022 | Part des personnes dont le diplôme le plus élevé est le BEP, le CAP, ou le bac [2022] | En % de la population non scolarisée de 15 ans ou plus | Transformation de variables des Statistiques Locales de l'INSEE |
| P_popu_non_diplo_brevet_2022 | Part des personnes qui n'ont pas de diplôme ou dont le diplôme le plus élevé est le brevet [2022] | En % de la population non scolarisée de 15 ans ou plus | Transformation de variables des Statistiques Locales de l'INSEE |
| P_eff_primaire_2023 | Part des effectifs salariés du secteur primaire [2023] | En % du total des effectifs salariés | Transformation de variables des Statistiques Locales de l'INSEE |
| P_eff_secondaire_2023 | Part des effectifs salariés du secteur secondaire [2023] | En % du total des effectifs salariés | Transformation de variables des Statistiques Locales de l'INSEE |

## Prétraitement et nettoyage des données

Nous importons notre jeu de données construit à partir du site de **Statistiques Locales** de l'INSEE, dont nous vérifions que l'importation s'est bien passée, et supprimons les **DROM**.

```{r}
don <- read.csv2("data.csv", skip=2, dec=".", na.strings="N/A - résultat non disponible")

# Suppression des DROM
don <- don[don$Code > 601 | don$Code < 101,]

#dim(don)
#lapply(don, class)

#L'importation s'est bien déroulée (287 zones d'emplois et 19 variables), nous pouvons mettre en oeuvre la sélection des individus et la préparation des variables
```

### Sélection des individus

Pour commencer, l'étape de sélection des individus impliquent de connaître l'existence de valeurs manquantes dans notre jeu de données, et de les identifier.

```{r}
table(is.na(don))
# Nous ne détectons pas de valeurs manquantes dans le jeu de données
```

Nous ne détectons pas de valeurs manquantes dans le jeu de données.

### Sélection des variables

Pour finir, nous devons nous occuper de sélectionner nos variables.
Ou, pour être plus précis, de les préparer.
En effet, notre jeu de données comporte, pour l'instant, 19 variables.
Nous avons autant de variables car une partie d'entre-elles doivent être fusionnées.

```{r}
## Renommage des variables pour rendre la programmation plus aisée
don <- don |>
  rename(Nb_emplois_LT_2022 = Nb.d.emplois.au.lieu.de.travail..LT..2022,
         P_eff_admi_2023 = Part.des.effectifs.admin..pub...enseign...santé.et.act..soc..2023,
         Nb_Crea_ent_2024 = Créations.d.entreprises..en.nombre..2024,
         P_etab_plus10_sal_2023 = Part.des.établissements.de.10.salariés.ou.plus.2023,
         Taux_cho_annu_moy_2024 = Taux.de.chômage.annuel.moyen.2024,
         P_popu_nn_dipl_2022 = Part.des.non.ou.peu.diplômés.dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_popu_brevet_2022 = Part.des.pers...dont.le.diplôme.le.plus.élevé.est.le.bepc.ou.le.brevet..dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_popu_CAP_2022 = Part.des.pers...dont.le.diplôme.le.plus.élevé.est.un.CAP.ou.un.BEP..dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_popu_bac_2022 = Part.des.pers...dont.le.diplôme.le.plus.élevé.est.le.bac..dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_popu_bac2_2022 = Part.des.diplômés.d.un.BAC.2.dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_popu_bac3_4_2022 = Part.des.diplômés.d.un.BAC.3..ou.BAC.4.dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_popu_bac5_ou_plus_2022 = Part.des.diplômés.d.un.BAC.5.ou.plus.dans.la.pop..non.scolarisée.de.15.ans.ou...2022,
         P_emplois_nn_sal_LT_2022 = Part.des.emplois.non.sal..dans.le.nb.d.emplois.au.LT.2022,
         P_eff_agri_2023 = Part.des.effectifs.de.l.agriculture..sylviculture.et.pêche.2023,
         P_eff_indus_2023 = Part.des.effectifs.de.l.industrie.2023,
         P_eff_constru_2023 = Part.des.effectifs.de.la.construction.2023,
         P_eff_com_transp_2023 = Part.des.effectifs.des.commerces..transports..services.divers.2023
         )|>
  ## Le nom des lignes devient la concaténation du code et du libellé des zones d'emplois
  mutate(Code_lib = paste0(Code, "_", Libellé)) |>
  remove_rownames() |>
  column_to_rownames("Code_lib")
```

Tout d'abord, en nous appuyant sur l'étude de l'INSEE [<https://www.insee.fr/fr/statistiques/8305516?sommaire=8306008>], nous construisons trois classes, fusions de variables :

-   la part des personnes dont le diplôme le plus élevé est un diplôme du supérieur dans la population non scolarisée de 15 ans ou plus

-   la part des personnes dont le diplôme le plus élevé est le BEP, le CAP, ou le bac dans la population non scolarisée de 15 ans ou plus

-   la part des personnes qui n'ont pas de diplôme ou dont le diplôme le plus élevé est le brevet, dans la population non scolarisée de 15 ans ou plus

Ensuite, nous fusionnons également nos 5 variables sur la part des effectifs dans un domaine d'activité, pour avoir les classes relatives au secteur :

-   la part des effectifs salariés du secteur primaire (agriculture, sylviculture, et pêche)

-   la part des effectifs salariés du secteur secondaire (industrie et construction)

-   la part des effectifs salariés du secteur tertiaire (commerces, transports, services divers, administration publique, enseignement, santé et action sociale)

Enfin, nous créons une variable qualitative, à savoir une variable binaire où l'individu prend la valeur 1 si sa part d'entreprises de plus de 10 salariés est supérieure à la moyenne nationale (18.1%).

```{r  }
## Transformation du jeu de données pour avoir nos variables explicatives
don_intermed <- don |>
  mutate(P_popu_sup_2022 = P_popu_bac2_2022 + P_popu_bac3_4_2022+P_popu_bac5_ou_plus_2022,
         P_popu_CAP_bac_2022 = P_popu_CAP_2022+P_popu_bac_2022,
         P_popu_non_diplo_brevet_2022 = P_popu_nn_dipl_2022 + P_popu_brevet_2022,
         P_eff_primaire_2023 = P_eff_agri_2023,
         P_eff_secondaire_2023 = P_eff_indus_2023 + P_eff_constru_2023,
         P_eff_tertiaire_2023 = P_eff_com_transp_2023 + P_eff_admi_2023,
         P_etab10sal_supmoynatio_2023 = factor(P_etab_plus10_sal_2023>=18.1, labels=c(0,1))) |>
  ### Spécification du package "dplyr::" car un conflit existe avec le package MASS, empêchant l'utilisation
  dplyr::select(!c(Code, Libellé, Nb_emplois_LT_2022, P_etab_plus10_sal_2023, P_popu_nn_dipl_2022, P_popu_brevet_2022, P_popu_CAP_2022,P_popu_bac_2022, P_popu_bac2_2022, P_popu_bac3_4_2022, P_popu_bac5_ou_plus_2022, P_eff_agri_2023, P_eff_indus_2023, P_eff_constru_2023, P_eff_com_transp_2023, P_eff_admi_2023))
```

Pour avoir nos 8 variables explicatives, nous délaissons du jeu de données la part des effectifs salariés du secteur tertiaire.
Ce choix se justifie par le fait que nous disposons des 2 autres secteurs, qu'il est celui avec la plus grande valeur (le secteur tertiaire est dominant en France, avec 76.1% des emplois totaux), et il présente un coefficient de corrélation très fort / supérieur à 0.8 avec la part des effectifs du secteur secondaire (coefficient à $0.94$ en valeur absolue).

```{r  }
## Suppression de la colonne relative à la part des effectifs salariés du tertiaire
don_final <- don_intermed |>
  dplyr::select(!c(P_eff_tertiaire_2023))
```

Afin de construire un modèle fiable, une analyse descriptive (univariée et bivariée) des données est nécessaire.
Cette phase nous permet d'établir des premières suppositions sur la pertinence des variables sélectionnées pour expliquer les écarts de taux de chômage entre les zones d'emplois de France métropolitaine (corrélation entre les variables, normalité des données).
Cette phase permet également d'identifier des valeurs extrêmes.

## Analyse descriptive univariée des données

### Analyse statistique

Dans un premier temps, nous produisons les statistiques descriptives basiques (moyenne, quantiles, écart-type) sur nos variables quantitatives.

```{r  }
## Affichage des statistiques descriptives basiques sur l'ensemble des variables
don_final |>
  dplyr::select(-P_etab10sal_supmoynatio_2023) |>
  summary()
```

En France métropolitaine, l'étendue du taux de chômage annuel moyen est de $10.7\ points\ de\ pourcentage$, laissant supposer qu'il y a des écarts non négligeables de taux de chômage entre les zones d'emplois, confirmant notre intérêt pour l'identification de variables expliquant ces écarts.
Disparités dans les données qui se retrouvent également au sein des variables explicatifs.
Ceci semble souligner des réalités économiques très diverses entre les zones d'emplois.

Cependant, nous constatons que l'écart de taux de chômage pour les 25% des zones d'emplois présentant le taux le plus élevé est plus large que pour les 25% présentant le taux le moins élevé.
Autrement dit, nous pouvons supposer l'existence de valeurs extrêmes dans notre jeu de données.
Valeurs extrêmes qui ne se restreignent pas au taux de chômage annuel moyen.
En effet, la variable relative à la création d'entreprises présente une valeur maximale à $209633$, ce qui est très largement éloignée de la valeur du $3^{ème}\ quartile$ ($2976$).
Idem avec la part des effectifs salariés du primaire : une valeur maximale à $25.6$% contre une valeur de Q3 à $2.75$%.
Ce constat sur la présence de valeurs extrêmes dans notre jeu de données reste à corroborer par la production de boîtes à moustaches et l'utilisation de méthodes statistiques dédiées à leur détection.

Qui plus est, les différences de moyenne entre les variables attestent d'une hétérogénéité.
Ce constat est cohérent avec le fait que nos variables ne sont pas toutes sur la même échelle.
Mais nous pouvons tout de même constater des écarts de moyennes sur des variables ayant la même échelle : la part moyenne des effectifs du primaire est de $2.361$% contre $23.81$% pour les effectifs du secondaire.
Pour ces deux dernières variables, l'écart semble cohérent au fait qu'en France métropolitaine, le secteur primaire est largement minoritaire.
Au vu des différences d'échelles entre les variables, nous pourrions intégrer une étape de centrage-réduction des données.
Mais, comme nous cherchons un modèle explicatif, cette étape n'est pas pertinente.
Elle rend les coefficients du modèle difficilement interprétables (la standardisation sert surtout à un modèle prédictif).

Intéressons-nous à l'écart-type de chacune des variables :

```{r}
## Affichage de l'écart-type de chacune des variables
don_final |>
  dplyr::select(-P_etab10sal_supmoynatio_2023) |>
  apply(MARGIN=2, FUN=sd) |>
  round(3)
```

L'analyse des écarts-types semble confirmer la supposition de l'existence de valeurs extrêmes dans notre jeu de données.
Pour la création d'entreprises, l'écart-type est de $13012.223$ unités légales, ce qui est très largement au-dessus de la moyenne ($3754.7$ unités légales).
Idem pour la part des effectifs salariés du secteur primaire qui présente un écart-type de $2.778$%, tandis que la moyenne est à $2.361$%.

### Analyse graphique

Pour confirmer nos hypothèses sur la présence de valeurs extrêmes dans nos données, appuyons sur des analyses graphiques des boîtes à moustaches, ainsi que des histogrammes.
Ces derniers permettent aussi d'émettre une supposition sur la normalité des données.

```{r  }
# Définition des fonctions qui permettront de générer les graphiques, ce dans un souci de réduire le nombre de lignes de codes.

## Histogramme
histo <- function(uneVar, xlab){
  ggplot(data = don_final, aes_string(x = uneVar)) +
    geom_histogram()+
    ggtitle(" ")+
    xlab(xlab)+
    ylab("Nombre d'observations")
}

## Boîte à moustaches
bp <- function(uneVar){
  ggplot(data = don_final, aes_string(y = uneVar)) +
    geom_boxplot()+
    ggtitle(paste("Boîte à moustaches de la variable",uneVar))
}

## Nuage de points croisant la variable à expliquer avec une variable explicative
scat <- function(x, x_char, num_fig){
  (ggplot(data = don_final, aes(x = x, y = Taux_cho_annu_moy_2024)) +
  geom_point(color = "darkgreen", alpha = 0.6) +
  geom_smooth(method = "lm", color = "red", se = FALSE, linewidth = 1.2) +
  geom_smooth()+
  labs(title = paste("Figure", num_fig, ": Taux de chômage", "VS", x_char), x = x_char, y = "Taux de chômage") +
  theme_minimal() +
  theme(plot.title = element_text(face = "bold")))
}
```

Commençons par l'analyse de la distribution du taux de chômage :

```{r message = FALSE}
## Définition d'un incrément sur le numéro de la figure
num_fig <- 1
histo_cho <- histo("Taux_cho_annu_moy_2024", "Taux de chômage annuel moyen")

grid.arrange(histo_cho, ncol = 1, top=textGrob(paste("Figure", num_fig, ": Distribution du taux de chômage annuel moyen")))
```

L'histogramme confirme que le marché du travail est majoritairement stable et concentré autour de la médiane.
Cependant, on peut remarquer l'existence d'excroissances sur les taux de chômage élevés, ce qui montre qu'il y a, si ce n'est des valeurs extrêmes, au moins des valeurs significativement plus élevées.
Dans une analyse ultérieure, ces cas extrêmes mériteront d'être examinés pour comprendre quels facteurs (économiques, éducatifs, etc.) peuvent expliquer de tels décrochages par rapport à la moyenne.
De plus, la distribution des observations semble légèrement se rapprocher d'une loi normale, si nous omettons les possibles des valeurs atypiques.

Poursuivons par l'analyse de la distribution des variables relatives aux diplômes :

```{r message = FALSE}
var_educ <- rbind(data.frame(part=don_final$P_popu_non_diplo_brevet_2022, nom_var="P_popu_non_diplo_brevet_2022"), data.frame(part=don_final$P_popu_CAP_bac_2022, nom_var="P_popu_CAP_bac_2022"), data.frame(part=don_final$P_popu_sup_2022, nom_var="P_popu_sup_2022"))

num_fig <- num_fig+1
var_educ |> ggplot(aes(y=part, x=nom_var)) +
    geom_boxplot() +
    theme(
      legend.position="none",
      plot.title = element_text(size=12)
    ) +
    ggtitle(paste("Figure", num_fig, ": Boîtes à moustaches sur les variables relatives au diplôme")) +
    xlab("")+
    ylab("Part dans la population non scolarisée de 15 ans ou plus")


num_fig <- num_fig+1
histo_brevet = histo("P_popu_non_diplo_brevet_2022", "Le diplôme le plus élevé est le brevet")
histo_bac = histo("P_popu_CAP_bac_2022", "Le diplôme le plus élevé est le CAP, le BEP, ou le bac")
histo_sup = histo("P_popu_sup_2022", "Le diplôme le plus élevé est issu du supérieur")

grid.arrange(histo_bac, histo_sup, ncol = 2, top=textGrob(paste("Figure", num_fig, ": Distribution des observations sur les variables relatives au diplôme")))
```

L'analyse de ces graphiques comparant la part de la population selon le niveau d'éducation révèle plusieurs points d'intérêt :

\- **Une inégalité de dispersion** : la part de la population non scolarisée dont le diplôme le plus élevé est issu du supérieur est la plus hétérogène (boîte plus large et écart-type à $6.464\ points\ de\ pourcentage$).
Cela témoigne du fait que les zones d'emplois sont plus disparates sur ce sujet.
À l'inverse, les zones d'emplois se distinguent moins les unes des autres sur la part des personnes dont le diplôme le plus élevé est le bac, le CAP ou le BEP (la boîte à moustache est moins large, témoignant d'une distribution plus homogène).

\- **Une distribution asymétrique** : les variables sur la *part des personnes dont le diplôme le plus élevé est le CAP/BEP/bac* ou *un diplôme du supérieur* semblent présenter de nombreuses valeurs extrêmes, respectivement en-deçà des frontières basses, et au-delà des frontières hautes.
L'existence de ses valeurs atypiques pourrait biaiser notre modèle.

\- **Une distribution des observations ne se rapprochant pas toujours d'une loi normale** : la distribution de la variable sur la *part de la population non scolarisée dont le diplôme le plus élevé est le brevet ou qui n'a pas de diplôme* semble se rapprocher d'une loi normale, ce qui n'est pas le cas pour les deux autres variables.
La distribution de la variable relative *au diplôme du supérieur* semble se rapprocher d'une loi du *khi-deux* (qui dérive de la loi normale).
Quant à la distribution de la variable relative *au diplôme du bac ou du CAP*, elle se rapprocherait d'une loi normale si on omet les valeurs atypiques sur une part de la population plutôt faible.

Par sa plus grande variabilité d'observations (et donc plus discriminante), nous pouvons supposer que la *part de la population dont le diplôme le plus élevé est issu du supérieur* serait plus pertinente que \*\*part de la population dont le diplôme le plus élevé est le bac, le CAP ou le BEP\* pour expliquer les écarts de taux de chômage entre les zones d'emplois.
Dans une moindre mesure *part de la population dont le diplôme le plus élevé est le brevet ou n'a pas de diplôme* est aussi plus pertinente.
Cependant, le fait que la normalité des distributions des observations ne semble pas flagrante, il est probable que nos résidus ne le soient, nuisant donc à la fiabilité des futurs modèles.

Poursuivons l'analyse avec la distribution des variables relatives aux secteurs d'activités des effectifs salariés :

```{r message = FALSE}
num_fig <- num_fig+1
histo_eff_prim <- histo("P_eff_primaire_2023", "Part des effectifs salariés du secteur primaire")
histo_eff_second <- histo("P_eff_secondaire_2023", "Part des effectifs salariés du secteur secondaire")

grid.arrange(histo_eff_prim, histo_eff_second, ncol = 2, top=textGrob(paste("Figure", num_fig, ": Distribution des variables relatives au secteur d'activité des salariés")))
```

L'analyse de ces graphiques permettant la comparaison entre la part des effectifs salariés du primaire et la part des effectifs salariés du secondaire révèle plusieurs points d'intérêt :

-   **Une inégalité de dispersion** : la distribution de *la part des effectifs salariés du secteur primaire* est caractérisée par une forte concentration des observations sur des proportions faibles (boîte à moustaches très aplatie), tandis que la distribution de la variable *la part des effectifs salariés du secteur secondaire* est plus étalée et suit une forme plus régulière, mais toujours avec une légère tendance vers les valeurs atypiques.

-   **Des distributions qui ne s'approchent pas distinctement d'une loi normale**.

Terminons l'analyse descriptive univariée avec la distribution des variables explicatives restantes :

```{r message = FALSE}
num_fig <- num_fig+1
histo_crea_ent <- histo("Nb_Crea_ent_2024", "Nombre de création d'entreprises")
histo_nn_sal <- histo("P_emplois_nn_sal_LT_2022", "Part des emplois non salariés au Lieu de Travail")

grid.arrange(histo_crea_ent, histo_nn_sal, ncol = 2, top=textGrob(paste("Figure", num_fig, ": Distribution des variables restantes")))
```

D'une part, nous pouvons constater que *la part des emplois non salariés au Lieu de Travail* semble présenter peu d'individus atypiques.
Sa dispersion semble s'approcher légèrement d'une loi normale.
D'autre part, comme nous l'avions constaté plus tôt avec l'analyse des quantiles, *le nombre de création d'unités légales* présente beaucoup de valeurs atypiques dans les valeurs hautes.

```{r}
don_final |>
  filter(Nb_Crea_ent_2024 >= 2976) |>
  arrange(desc(Nb_Crea_ent_2024))
```

Ces valeurs atypiques en termes de création d'entreprises concernent notamment les zones d'emplois des métropoles françaises comme Marseille, Bordeaux, Toulouse, Lyon, et surtout Paris (5 fois plus que Lyon qui se distingue lui-même des autres zones d'emplois).
Ces valeurs atypiques, en particulier Paris, pourraient fortement nuire aux modèles en influençant fortement la droite de régression.
De plus, la dispersion des observations indique une distribution très éloignée de la loi normale.
Une attention toute particulière devra être portée sur cette variable, avec probablement une transformation à opérer.

## Analyse descriptive bivariée des données

Dans un second temps, analysons les variables en les croisant entre-elles.

### Corrélation des variables explicatives vis à vis de Y

```{r}
num_fig <- num_fig+1
don_final |> ggplot(mapping = aes(y=Taux_cho_annu_moy_2024 , x=P_etab10sal_supmoynatio_2023 , fill=P_etab10sal_supmoynatio_2023))+
  geom_boxplot()+
  ggtitle(paste("Figure", num_fig, ": Boxplot du taux de chômage selon si la part des entreprises de plus de 10 salariés est au-dessus à la moyenne"))+
  xlab("Au-dessus (1) ou non (0) de la moyenne nationale (18.1%)")+
  ylab("Taux de chômage annuel moyen")
```

Contrairement à ce que l'on pourrait intuitivement attendre, ce graphique suggère que le taux de chômage annuel moyen n'est pas significativement influencé la présence ou non d'entreprises de plus de 10 salariés dont la part surpasse la moyenne nationale.
L'impact semble se situer davantage sur les extrêmes : la présence d'une plus forte proportion de grandes entreprises dans le Groupe 1 semble légèrement "protéger" les territoires en réduisant la fréquence et la sévérité des taux de chômage les plus élevés.
Toutefois, les deux distributions restent globalement très similaires.

Analysons les relations entre les variables associées au niveau de diplôme et le taux de chômage annuel moyen :

```{r message = FALSE}
num_fig <- num_fig+1
# --- 1. Relation entre le Taux de Chômage et Population non/peu diplômée ---
scat(don_final$P_popu_non_diplo_brevet_2022, "Part de la population dont le diplôme le plus élevé est le brevet ou n'est pas diplômée", num_fig)

num_fig <- num_fig+1
# --- 2. Relation entre Taux de Chômage et Population niveau CAP/Bac ---
scat(don_final$P_popu_CAP_bac_2022, "Part de la population dont le diplôme le plus élevé est le bac/CAP/BEP", num_fig)

num_fig <- num_fig+1
# 3. Relation entre Taux de Chômage et Population diplômée du supérieur 
scat(don_final$P_popu_sup_2022, "Part de la population dont le diplôme le plus élevé est issu du supérieur", num_fig)
```

L'analyse de ces trois nuages de points semble démontrer l'existence d'un lien linéaire avec le taux de chômage annuel moyen, mais pas pour toutes les variables.
D'une part, *la part de la population dont le diplôme le plus élevé est le brevet ou n'a pas de diplôme* semble être celle (parmi les 3) à avoir le lien linéaire le plus fort, la pente de la droite étant la plus prononcée.
Ce lien linéaire est positif : plus la zone d'emploi présente une proportion élevée de personnes peu ou pas diplômées, plus son taux de chômage est élevé.
D'autre part, les deux autres variables semblent avoir un lien linéaire plus faible, la pente de la droite de régression est moins prononcée.
Ces relations linéaires sont négatives.
Autrement dit, une zone d'emploi avec une part importante de personnes ayant acquis un diplôme supérieur au brevet (CAP/bac ou diplôme du supérieur) garantit un taux de chômage plus faible.
Malgré tout, les nuages de points sont très dispersés et ne suivent pas distinctement la droite de régression.
On peut notamment le voir avec celui croisant *le taux de chômage annuel moyen* et *la part de la population dont le diplôme le plus élevé est le bac, le CAP ou le BEP,* où les observations sont très concentrées sur les mêmes valeurs de la seconde variable, mais se distinguent du tout au tout au niveau du taux de chômage.
Cela laisse donc supposer que, malgré la droite de régression, la relation linéaire n'est peut-être pas pour autant significative.
Qui plus est, nous pouvons constater avec la forme particulière du lissage LOESS, qu'un effet non linéaire est probablement plus pertinent pour représenter la relation avec *le taux de chômage annuel moyen*.

Analysons les relations entre les variables associées au secteur d'emploi et le taux de chômage annuel moyen :

```{r message=FALSE}
# # --- 1. Relation Chômage vs. Effectifs Primaires ---
# scat(don_final$P_eff_primaire_2023, "Part des effectifs salariés dans le secteur primaire")

num_fig <- num_fig + 1
# --- 2. Relation Chômage vs. Effectifs Secondaires ---
scat(don_final$P_eff_secondaire_2023, "Part des effectifs salariés dans le secteur secondaire", num_fig)
```

*La part des effectifs salariés du secteur secondaire* semble présenter une relation linéaire significative au vu de sa pente négative relativement prononcée : plus la zone d'emploi présente une part des effectifs salariés dans le secteur secondaire élevée, plus le taux de chômage diminue.
Ce constat contredit notre hypothèse de recherche à son sujet.
Il est envisageable que cette relation négative entre *la part des effectifs salariés du secteur secondaire* et *le taux de chômage annuel moyen* soit due au fait que dans les zones d'emplois avec la part des effectifs salariés du secteur secondaire la plus élevée sont probablement celles qui ont la population non scolarisée la mieux qualifiée pour les emplois proposés (donc faiblement diplômées dans ce cas).
Pour autant, le nuage de points ne suit pas distinctement la droite de régression.

Quant aux autres variables, les droites de régression présentent une pente très faible, signe d'une relation linéaire très peu significative.
Qui plus est, le nuage de points de *la part des effectifs salariés du secteur primaire* et du *nombre de créations d'entreprises* est très peu lisible du fait de valeurs très élevées qui aplatissent le nuage de points.

```{r message=FALSE}
num_fig <- num_fig + 1
scat(don_final$Nb_Crea_ent_2024, "Nombre d'unités légales créées en 2024", num_fig)
```

### Corrélation (de Pearson) entre les variables explicatives

Pour finir notre analyse bivariée entre les variables, regardons les corrélations entre les variables explicatives, ce afin d'identifier de possibles problèmes de multicolinéarité :

```{r}
num_fig <- num_fig + 1
tab_corr <- don_final |> dplyr::select(-c(Taux_cho_annu_moy_2024, P_etab10sal_supmoynatio_2023))

corrplot(cor(tab_corr),
         method = "number",
         type = "upper",
         diag = FALSE,
         tl.col = "black",
         bg = "black",
         number.cex = 0.8,
         tl.cex = 0.7,
         title = paste("Figure", num_fig, ": Matrice de corrélation de Pearson")) 
```

En nous appuyant sur la matrice des coefficients de corrélation, nous remarquons que les variables relatives à la part des personnes ayant un certain niveau de diplôme sont fortement corrélées (au-delà de $0.8$ en valeur absolue) entre elles, ce qui paraît finalement logique (puisqu'elles mesurent peu ou prou la même chose).
Au moment de la modélisation, nous aurons donc très probablement un problème de multicolinéarité.
Ce problème de multicolinéarité sous-évaluera la statistique du test de Student, et donc augmentera le risque d'accepter la non-significativité du coefficient du modèle.
Pour les autres variables explicatives, les coefficients de corrélation de Pearson semblent relativement peu élevés : le coefficient le plus élevé est de $-0.522$ entre *le nombre d'unités légales créées* et *la part de la population dont le diplôme le plus élevé est le bac, le CAP ou le BEP*.
Autrement dit, plus la part de la population dont le diplôme le plus élevé est le bac/CAP/BEP est importante, moins il y a de créations d'entreprises.
On a aussi un coefficient de corrélation de $-0.502$ entre *la part de la population dont le diplôme le plus élevé est issue du supérieur* et *la part des effectifs salariés du secteur secondaire* : plus la part de la population ayant un diplôme du supérieur est élevée, plus la part des effectifs salariés du secondaire est faible.

Complétons l'analyse sur les problèmes de colinéarité avec les VIFs (les facteurs d'inflation de la variance).
C'est un coefficient multiplicateur qui sert d'indicateur de colinéarité.
Plus il est élevé, plus la variable associée est liée à au moins une autre variable explicative.
Dans la pratique, il n'y a pas de consensus sur le seuil, mais en général un seuil de 5 est utilisé.
Autrement dit, nous considérerons qu'une variable explicative présente une colinéarité lorsque son VIF dépasse le seuil de $5$ :

```{r}
reg=lm(Taux_cho_annu_moy_2024~., data=don_final)

print("VIF :")
vif(reg)
print("Racine carrée des VIF :")
sqrt(vif(reg))
```

Nous notons que les trois variables relatives au niveau de diplôme sont fortement corrélées à d'autres régresseurs, en particulier *la part de la population dont le diplôme le plus élevé est issue du supérieur* (*P_popu_sup_2022*).
Ce dernier présente un coefficient dont l'écart-type est *84.98 fois* plus grand qu'il ne le serait si la part de la population dont le diplôme le plus élevé est issu du supérieur n'était pas corrélée aux autres variables.

Face à cette problématique de la multicolinéarité, la meilleure solution serait d'utiliser des **méthodes de régularisation** (Ridge, Lasso, ElasticNet).
Mais dans le cadre de cette étude, nous envisageons plutôt une **sélection de variables**.

**Pour résumer, notre jeu de données présente quelques indices quant à la qualité réduite de la modélisation. Les nuages de points croisant les variables explicatives avec le taux de chômage annuel moyen ne laissent pas, par la dispersion des observations, entrevoir une relation linéaire très pertinente, et donc un pouvoir explicatif très fort. Nous notons aussi la probable existence de valeurs extrêmes qui peuvent influencer les paramètres du modèle, ainsi que la multicolinéarité qui rend le modèle instable et les coefficients difficilement interprétables. Malgré tout, nous décidons de construire notre premier modèle sans tenir compte de ces constats, afin d'avoir une première approche du sujet.**

# **Analyse et discussion des résultats**

Après cette phase préparatoire, nous pouvons commencer la phase de modélisation afin de construire un modèle satisfaisant nous permettant d'expliquer les écarts de taux de chômage annuel moyen entre les zones d'emplois de France métropolitaine.
Cette partie implique la construction de modèle, en partant du modèle complet en RLM jusqu'à des modèles comprenant des spécifications et une sélection de variables.
Le choix du meilleur modèle se fera en s'appuyant sur le coefficient de détermination $R^2$ (ainsi que le $R^2_{ajusté}$ qui prend en considération l'inflation du $R^2$ due au nombre de variables explicatives introduites dans le modèle) qui indique le pouvoir explicatif du modèle.
Ce choix s'appuiera également sur deux tests :

$Test\ de\ Fisher :$ $H_0: tous\ les\ coefficients\ (sauf\ la\ constante)\ sont\ nuls \\ H_1: au\ moins\ un\ des\ coefficients\ est\ non\ nul$

$Test\ de\ Student :$ $H_0: le\ coefficient\ est\ nul \\ H_1: le\ coefficient\ est\ non\ nul$

Une fois que nous aurons obtenu un modèle que nous jugerons satisfaisant, nous testerons les hypothèses MCO assurant la robustesse des résultats.
Nous nous laissons aussi la possibilité de compléter par des analyses complémentaires comme un changement structurel ou la prise en compte d'effets croisés.

## Modélisation principale

Commençons par chercher notre meilleur modèle.

### Modèle complet

Notre $1^{er}$ modèle s'appuie sur l'ensemble du jeu de données, sans transformation, ni sélection de variables.
L'objectif est d'avoir une première idée sur la pertinence du jeu de données : $Taux.de.chômage_i = \beta_0 + \beta_1 Nb.Crea.ent.2024_{i} + \beta_2 P.emplois.nn.sal.LT.2022_{i}$ $+ \beta_3 P.popu.sup.2022_{i} + \beta_4 P.popu.CAP.bac.2022_{i}$ $+ \beta_5 P.popu.non.diplo.brevet.2022_{i} + \beta_6 P.eff.primaire.2023_{i}$ $+ \beta_7 P.eff.secondaire.2023_{i} + \beta_8 P.etab10sal.supmoynatio.2023 + \varepsilon_i$

```{r}
num_tab <- 1
print(paste("Tableau", num_tab,": Modèles de Régression Linéaire Multiple"))
reg_comp=lm(Taux_cho_annu_moy_2024~.,data=don_final)
summary(reg_comp)
```

Nous obtenons un modèle assez peu satisfaisant.

-   Pour jauger la qualité d'ajustement, nous nous appuyons sur le $R^2 = 0.3332$ qui est encourageant : $33.32$% des variations du taux de chômage annuel moyen par zones d'emplois de France métropolitaine sont expliquées par le modèle complet.

-   Pour jauger si le modèle est globalement satisfaisant, nous nous appuyons sur le test de Fisher($H_0: β_1=β_2=β_3=β_4=β_5=β_6=β_7=β_8=0\ \ vs.\ H_1: β_i <> 0$).
    Sa p-valeur ($< 2.2e-16,\ F_{obs}=17.37$) est largement inférieure au risque $α=5$% (voire $α=1$%), nous amenant à rejeter l'hypothèse nulle.
    Ainsi, au moins un des coefficients du modèle est non nul.

Nous pouvons constater que l'hypothèse nulle du test de Student ($H_0: β_i=0\ \ vs.\ H_1: β_i<>0$) sur chacune des variables explicatives est rejetée au risque $α=5$% pour seulement deux variables : *la part des effectifs salariés du secteur secondaire* ($t_{obs} = -6.882,\ p_{value} = 3.92e-11$) et *la part des effectifs salariés du secteur primaire* ($t_{obs} = -2.283,\ p_{value} = 0.0232$).
Ainsi, leur coefficient est fortement significatif mais plutôt faible :

-   si *la part des effectifs salariés du secteur secondaire* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.09195\ points\ de\ pourcentage$, toute chose égale par ailleurs.

-   si *la part des effectifs salariés du secteur primaire* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.07757\ points\ de\ pourcentage$, toute chose égale par ailleurs.

Au risque $α=10$%, nous rejetons également l'hypothèse nulle pour *la part des emplois non salariés au Lieu de Travail* ($t_{obs} = -1.813,\ p_{value} = 0.0709$).

Pour les autres variables explicatives, nous acceptons l'hypothèse de non-significativité du coefficient.
Par ailleurs, nous pouvons noter que la p-valeur pour le test de Student sur *la part de la population dont le diplôme le plus élevé est issu du supérieur* ($t_{obs} = 0.032,\ p_{value} = 0.9748$) et *la part de la population dont le diplôme le plus élevé est le cAP, le BEP ou le bac* ($t_{obs} = -0.025,\ p_{value} = 0.9803$) sont très proche de 1, donc nous acceptons presque sans aucun doute la non-significativité du coefficient.
Nous pouvons supposer que ce soit dû à la colinéarité entre les deux variables.

Au vu des résultats de ce $1^{er}$ modèle, et en nous appuyant sur l'analyse statistique des données, il convient que le modèle doit être amendé par une spécification du modèle.Autrement dit, nous devons tenir compte de la complexité du modèle, de l'existence d'effets non linéaires.
En cela, nous n'analysons pas la robustesse des résultats pour le moment.
Nous vérifierons les hypothèses MCO sur un modèle que nous jugerons être le meilleur.
Malgré tout, nous souhaitons prendre connaissance des valeurs atypiques qui influencent les paramètres de notre modèle (considérant notamment les valeurs très élevées des métropoles dans la création d'entreprises).
Pour cela, nous regardons le graphique relatif aux distances de Cook pour chaque observation :

```{r  }
num_fig <- num_fig + 1
## Distance de Cook
plot(reg_comp, which = 4, main=paste("Figure", num_fig, ": Distance de Cook pour chaque observation"))
don_final["1109_Paris",]
```

Nous notons que la zone d'emploi de Paris influence très fortement les paramètres de notre modèle.
En effet, la distance de Cook pour cette observation est très largement au-dessus des autres, et est largement supérieur au seuil de 1.
Cette zone d'emploi avait déjà retenu notre attention lorsque nous réalisions nos statistiques descriptives sur les données, puisqu'elle présente le plus grand nombre d'entreprises créées, et ce de très loin.
Nous pouvions voir sur la **figure 12** que sa présence amenait à l'écrasement du nuage de points vers les petites valeurs.
Aussi, en regardant ses valeurs sur les autres variables, nous constatons que sa part de la population dont le diplôme le plus élevé est issue du supérieur est proche du maximum, tout comme sa part des effectifs salariés du secondaire est proche du minimum.
Mais pour ces deux variables, les nuages de points ne laissaient pas entrevoir une influence (les valeurs ne s'éloignent pas conséquemment du nuage de points).

### Modèle "niveau-log" (logarithme du nombre d'unités légales créées)

Pour remédier au problème de l'influence de cette observation sur les paramètres du modèle, nous pourrions supprimer cette zone d'emploi du jeu de données.
Mais cela revient à perdre de l'information.
Une meilleure solution serait de limiter l'influence de cette observation (voire d'autres observations) en passant au logarithme le nombre de création d'unités légales.
Bien que les nuages de points ne nous permettent pas de clairement reconnaître d'effets non linéaires (nuages de points souvent dispersés), la transformation de cette variable paraît pertinente : $Taux.de.chômage_i = \beta_0 + \beta_1 log(Nb.Crea.ent.2024_{i}) + \beta_2 P.emplois.nn.sal.LT.2022_{i}$ $+ \beta_3 P.popu.sup.2022_{i} + \beta_4 P.popu.CAP.bac.2022_{i}$ $+ \beta_5 P.popu.non.diplo.brevet.2022_{i} + \beta_6 P.eff.primaire.2023_{i}$ $+ \beta_7 P.eff.secondaire.2023_{i} + \beta_8 P.etab10sal.supmoynatio.2023 + \varepsilon_i$

```{r  }
reg_niv_log <- lm(Taux_cho_annu_moy_2024~log(Nb_Crea_ent_2024)+P_emplois_nn_sal_LT_2022+P_popu_sup_2022+P_popu_CAP_bac_2022+P_popu_non_diplo_brevet_2022+P_eff_primaire_2023+P_eff_secondaire_2023+P_etab10sal_supmoynatio_2023,data=don_final)

num_tab <- num_tab + 1
stargazer(reg_comp, reg_niv_log, title=paste("Tableau", num_tab,": Modèles de régression log linéaire"), align=TRUE, type="text", digits=4)
```

La spécification logarithmique du nombre de créations d'entreprises a permis d'accroître de façon non négligeable la qualité d'ajustement : $R^2= 0.4154$ (soit près de $8\ points\ de\ pourcentage$ de plus que le modèle initial) --\> $41.54$% des variations du taux de chômage annuel moyen par zones d'emplois de France métropolitaine sont expliquées par le modèle.
Le modèle reste globalement satisfaisant, avec le rejet de l'hypothèse nulle du test de Fisher ($F_{obs} = 24.69$, $p_{value} < 2.2e-16$).
Quant aux tests individuels de significativité des coefficients de chaque variable ($H_0: β_i=0\ \ vs.\ H_1: β_i<>0$), le résultat est à nuancer :

\- l'hypothèse nulle est toujours rejetée au risque $α=5$% (et même $α=1$%) pour *la part des effectifs salariés du secteur secondaire* mais le coefficient est moins élevé --\> si *la part des effectifs salariés du secondaire* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.0640\ points\ de\ pourcentage$, toute chose égale par ailleurs.

-   l'hypothèse nulle pour *la part des effectifs salariés du secteur primaire* n'est plus rejetée au risque $α=5$%, mais au risque $α=10$% et le coefficient est moins élevé.

-   l'hypothèse nulle pour *le logarithme du nombre d'entreprises créées* ($t_{obs} = 6.268,\ p_{value} = 1.39e-09$) est rejetée au risque $α=5$% (et même $α=1$%) --\> si *le nombre d'entreprises créées* est plus élevé de $1$% dans une zone d'emploi, son taux de chômage sera plus élevé de $0.0096027\ point\ de\ pourcentage$, toute chose égale par ailleurs.

Cette relation a de quoi surprendre, mais elle pourrait s'expliquer par le fait que s'il y a beaucoup d'entreprises créées dans une zone d'emploi, c'est qu'il y a probablement un taux de chômage élevé.
Un autre point à prendre en compte est qu'un taux de chômage élevé, malgré de nombreuses créations d'entreprises, peut être provoqué par encore plus de défaillances d'entreprises (voire de plans sociaux).
Nous avons donc un modèle plus satisfaisant.

### Modèle "log-log" (logarithme du taux de chômage annuel moyen et logarithme du nombre de création d'unités légales)

Nous appuyant sur la distribution de la variable à expliquer qui semble présenter quelques valeurs élevées, nous décidons de tester un modèle log-log (en conservant donc la transformation logarithmique du nombre d'unités légales créées) : $log(Taux.de.chômage_i) = \beta_0 + \beta_1 Nb.Crea.ent.2024_{i} + \beta_2 P.emplois.nn.sal.LT.2022_{i}$ $+ \beta_3 P.popu.sup.2022_{i} + \beta_4 P.popu.CAP.bac.2022_{i}$ $+ \beta_5 P.popu.non.diplo.brevet.2022_{i} + \beta_6 P.eff.primaire.2023_{i}$ $+ \beta_7 P.eff.secondaire.2023_{i} + \beta_8 P.etab10sal.supmoynatio.2023 + \varepsilon_i$

```{r}
reg_log_log <- lm(log(Taux_cho_annu_moy_2024)~log(Nb_Crea_ent_2024)+P_emplois_nn_sal_LT_2022+P_popu_sup_2022+P_popu_CAP_bac_2022+P_popu_non_diplo_brevet_2022+P_eff_primaire_2023+P_eff_secondaire_2023+P_etab10sal_supmoynatio_2023, data=don_final)

num_tab <- num_tab + 1
stargazer(reg_niv_log, reg_log_log, title=paste("Tableau", num_tab,": Modèles de régression log linéaire"), align=TRUE, type="text", digits=4)
```

Le modèle log-log a permis une augmentation légère de la qualité d'ajustement : $R^2= 0.4230$ --\> $42.30$% des variations du taux de chômage annuel moyen par zones d'emplois de France métropolitaine sont expliquées par le modèle.
Le modèle reste globalement satisfaisant, avec le rejet de l'hypothèse nulle du test de Fisher ($F_{obs} = 25.4766$, $p_{value} < 2.2e-16$).
Quant aux tests individuels de significativité des coefficients de chaque variable ($H_0: β_i=0\ \ vs.\ H_1: β_i<>0$), il n'y a pas de changement notable :

-   l'hypothèse nulle est rejetée au risque $α=5$% (et même $α=1$%) pour *la part des effectifs salariés du secteur secondaire* --\> si *la part des effectifs salariés du secondaire* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.0089$%, toute chose égale par ailleurs.

-   l'hypothèse nulle pour *le logarithme du nombre d'entreprises créées* est rejetée au risque $α=5$% (et même $α=1$%) --\> si *le nombre d'entreprises créées* est plus élevé de $1$% dans une zone d'emploi, son taux de chômage sera plus élevé de $0.1322$%, toute chose égale par ailleurs.

Nous avons un modèle légèrement plus satisfaisant que le précédent.

### Modèle "log-log" avec sélection des variables

Nous disposons d'un modèle plus satisfaisant en termes de pouvoir explicatif, mais nous constatons que le test de Student amène au non-rejet de l'hypothèse de nullité pour la plupart des coefficients du modèle.
Nous rappelant avoir détecté de la multicolinéarité dans notre jeu de données (avec les variables relatives au diplôme), l'instabilité des coefficients est donc compréhensible.
Pour y remédier, nous décidons de réaliser une sélection de variables.
Nous avons le choix entre plusieurs approches (*forward*, *backward*).
Par souci de clarté, nous avons retenu celui qui offrait le meilleur modèle, soit l'approche *backward*.
Cette approche part du modèle le plus complexe, et supprime une à une les variables qui apportent le moins d'information au modèle :

```{r}
# Modèle de régression en approche backward
reg_backward <- stepAIC(reg_log_log, direction = "backward", 
                      trace = FALSE)
num_tab <- num_tab + 1
stargazer(reg_log_log, reg_backward, title=paste("Tableau", num_tab,": Modèles de régression log linéaire"), align=TRUE, type="text", digits=4)
summary(reg_backward)
```

La sélection de variables en backward sur le modèle "log-log" amène à l'exclusion du modèle de $3$ variables explicatives : *la part de la population dont le diplôme le plus élevé est le brevet ou n'en a pas*, *le nombre d'emplois non salariés au Lieu de Travail*, et *La zone d'emploi présente-t-elle une proportion d'entreprises de plus de 10 salariés supérieure à la moyenne nationale (18.1%) ?*

Pour la $1^{ère}$ citée, cette non-sélection est paradoxale car c'est celle des 3 variables sur le diplôme qui est le plus corrélée au taux de chômage annuel moyen.
Qui plus est, la part de la population dont le diplôme le plus élevé est issu du supérieur est fortement corrélée aux deux autres variables (qui elles ne sont pas aussi fortement corrélées entre elles).

Malgré tout, nous obtenons un modèle bien plus satisfaisant que les autres modèles construits précédemment.

La qualité d'ajustement est convenable : $R^2= 0.4204$ --\> $42.04$% des variations du taux de chômage annuel moyen par zones d'emplois de France métropolitaine sont expliquées par le modèle.
Pour le comparer avec le modèle "log-log" sans sélection de variables (donc avec plus de variables), nous pouvons nous appuyer sur le $R^2_{ajusté}$, qui tient compte du nombre de variables explicatives.
Ainsi, le modèle impliquant la sélection de variables est mieux car son $R^2_{ajusté}= 0.4101$ (contre $R^2_{ajusté}= 0.4064$).
Le modèle est globalement satisfaisant, puisque, d'après le test de Fisher ($H_0: β_1=β_2=β_3=β_4=β_5=β_6=β_7=β_8=0\ \ vs.\ H_1: β_i <> 0$), nous rejetons l'hypothèse nulle ($F_{obs} = 24.69$, $p_{value} < 2.2e-16$).
Autrement dit, au moins un des coefficients du modèle est significativement non nul.

Surtout, la sélection des variables par une approche *backward* a permis d'accroître le nombre de paramètres significativement non nul selon le test de Student ($H_0: β_i=0\ \ vs.\ H_1: β_i<>0$) :

-   l'hypothèse nulle pour *le logarithme du nombre d'entreprises créées* ($t_{obs} = 6.816,\ p_{value} = 5.69e-11$) est rejetée au risque $α=5$% (et même $α=1$%) --\> si *le nombre d'entreprises créées* est plus élevé de $1$% dans une zone d'emploi, son taux de chômage sera plus élevé de $0.125348$%, toute chose égale par ailleurs.

-   l'hypothèse nulle pour *la part de la population non scolarisée de 15 ans ou plus dont le diplôme le plus élevé est issu du supérieur* ($t_{obs} = -13.107,\ p_{value} < 2e-16$) est rejetée au risque $α=5$% (et même $α=1$%) --\> si *la part de la population dont le diplôme le plus élevé est issu du supérieur* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.042756$%, toute chose égale par ailleurs.

-   l'hypothèse nulle pour *la part de la population non scolarisée de 15 ans ou plus dont le diplôme le plus élevé est le bac, le CAP ou le BEP* ($t_{obs} = -6.772,\ p_{value} =7.42e-11$) est rejetée au risque $α=5$% (et même $α=1$%) --\> si *la part de la population dont le diplôme le plus élevé est le bac, le CAP ou le BEP* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.036413$%, toute chose égale par ailleurs.

-   l'hypothèse nulle pour *la part des effectifs salariés du secteur secondaire* ($t_{obs} = -5.554,\ p_{value} =6.46e-08$) est rejetée au risque $α=5$% (et même $α=1$%) --\> si *la part des effectifs salariés du secteur secondaire* est plus élevée $d'un\ point\ de\ pourcentage$ dans une zone d'emploi, son taux de chômage sera plus faible de $0.009215$%, toute chose égale par ailleurs.

Quant à *la part des effectifs salariés du secteur primaire*, le test de Student nous amène au non-rejet de l'hypothèse nulle au risque $α=5$% (et même $α=10$%) ($t_{obs} = -1.442,\ p_{value} =0.15$)

## Robustesse des résultats

Nous considérons avoir construit un modèle de **R**égression **L**inéaire **M**ultiple satisfaisant avec ce modèle "log-log" incluant une sélection de variables sur une approche *backward*.
Pour nous assurer de sa fiabilité, en particulier pour ce qui est des tests d'hypothèses, nous devons analyser la robustesse des résultats.
Plus précisément, nous souhaitons vérifier les hypothèses fondamentales du modèle des **M**oindres **C**arrés **O**rdinaires, hypothèses qui portent sur les résidus (l'écart entre la valeur réelle et la valeur estimée des $y_i$) :

### Résidus centrés

Dans un premier temps, nous cherchons à démontrer l'hypothèse de centrage des résidus.
Pour cela, nous réalisons le test d'hypothèse suivant :

$Test\ de\ Student :$ $H_0: moy_{résidus}=0 \\ H_1: moy_{résidus}<>0$

```{r  }
t.test(reg_backward$residuals)
```

Nous acceptons l'hypothèse nulle au risque $α=5$% ($t_{obs} = -5.7119e-16,\ p_{value} = 1$).
Les résidus du modèle "log-log" avec sélection des variables sont donc centrés.
L'hypothèse de centrage des bruits est démontrée.

### Normalité des résidus

Dans un second temps, nous cherchons à démontrer l'hypothèse de normalité des résidus du modèle choisi.
Cette normalité des résidus est très importante car elle garantit la fiabilité des tests d'hypothèses.
Pour savoir si nos résidus sont normalement distribués, nous pouvons effectuer un $test\ de\ Shapiro-Wilk$ : $H_0: les\ résidus\ suivent\ une\ loi\ normale\ \\ H_1: les\ résidus\ ne\ suivent\ pas\ une\ loi\ normale$

```{r}
shapiro.test(reg_backward$residuals)
```

Nous constatons le non-rejet de l'hypothèse nulle de normalité de la distribution des résidus avec une $p_{value} = 0.913$ largement supérieur au risque $α=5$%.
Pour renforcer l'analyse, nous complétons avec une analyse graphique.
Nous construisons notamment le graphique **Quantile-Quantile**, qui permet de comparer la distribution des données à une distribution théorique d'une loi normale, ce par le biais des quantiles.Un alignement en ligne droite des résidus démontre que les résidus sont approximativement normaux.

```{r  }
num_fig <- num_fig + 1
print(paste("Figure", num_fig,":"))
ols_plot_resid_qq(reg_backward)

num_fig <- num_fig + 1
print(paste("Figure", num_fig,":"))
ols_plot_resid_hist(reg_backward)

num_fig <- num_fig + 1
plot(reg_backward, which = 1, main=paste("Figure", num_fig,":"))
```

Nous pouvons constater que la ligne Q-Q correspond en partie aux points de données.
Nous notons tout de même que la distribution s'écarte de la ligne de référence au niveau des queues, suggérant que des résidus sont plus extrêmes en valeurs que ce qu'ils devraient être sous l'hypothèse d'une loi normale.
Mais cet écart n'est pas considérable.
Des graphiques complémentaires sur les résidus du modèle nous permettraient de préciser notre réflexion.
L'histogramme des résidus semblen se rapprocher d'une loi normale, avec une relative symétrie et l'absence de valeurs aberrantes (les deux barres aux extrémités ne semblent pas être d'une taille déraisonnable).
Quant au nuage de points croisant les valeurs ajustées et les résidus, les résidus semblent dispersés aléatoirement autour de la ligne horizontale à 0.
Autrement dit, il n'y a pas de forme particulière qui semble clairement se dégager.

Souhaitant savoir si des observations, notamment Paris, influencent encore les paramètres du modèle, nous reconstruisons le graphique relatif à la distance de Cook :

```{r  }
num_fig <- num_fig + 1
## Distance de Cook
plot(reg_backward, which = 4, , main=paste("Figure", num_fig, ": Distance de Cook pour chaque observation"))
```

Le graphique démontre qu'il n'y a plus aucune valeur atypique qui influence les paramètres du modèle.
En effet, nous pouvons voir que les valeurs des distances sont largement en dessous du seuil de 1.

Ainsi, le modèle "log-log" avec sélection des variables vérifie donc l'hypothèse de normalité de la distribution des résidus.

### Hétéroscédasticité des résidus

Dans un troisième temps, nous cherchons à vérifier l'hypothèse d'homoscédasticité, qui stipule que la variance des erreurs (résidus) est constante pour toutes les observations.
Si l'on ne vérifie pas cette hypothèse, et que l'on découvre qu'il y a de l'hétéroscédasticité (c'est-à-dire que la variance des erreurs n'est pas constante), cela n'affecte pas le fait que les estimateurs MCO restent non biaisés (ils restent centrés sur la vraie valeur), mais cela les rend inefficaces.
Pour être plus précis, les marges d'erreur (écarts-types) de ces estimations sont fausses, rendant les tests non fiables.

#### Détection de l'hétéroscédasticité

Pour commencer, nous avions déjà eu un aperçu de cette problématique lorsque nous analysions la normalité des résidus.
En effet, le nuage de points croisant les résidus aux valeurs estimées du taux de chômage annuel moyen ne semble pas démontrer un accroissement de la dispersion des résidus avec les estimations.
Mais pour nous assurer de ce constat, nous pouvons réaliser un $test\ de\ Breusch-Pagan$ d'égalité des variances de résidus : $H_0: σ_{1}^2=σ_{2}^2=...=σ_{n}^2 \\ H_1: σ_{1}^2<>σ_{2}^2<>...<>σ_{n}^2$

```{r}
bptest(reg_backward)
```

Nous constatons le non-rejet de l'hypothèse nulle d'égalité des variances de résidus avec une $p_{value} = 0.05086$ supérieur au risque $α=5$%.
Mais, il n'est supérieur que de quelques millièmes au seuil, seuil qui est un choix arbitraire.
Si nous avions choisi un risque plus élevé, nous aurions dû rejeter l'hypothèse.
Ainsi, nous ne sommes pas totalement confiants quant à la vérification de l'hypothèse d'homoscédasticité des aléas.
Complétons la détection de l'hétéroscédasticité par quelques graphiques, tel que le nuage de points croisant la racine carrée des valeurs absolues des résidus standardisés avec les estimations du taux de chômage annuel moyen (“Scale-Location”) :

```{r}
num_fig <- num_fig + 1
print(paste("Figure", num_fig, " :"))
plot(reg_backward, which = 3, main=paste("Nuage de points des estimations de y par la racine carrée de la valeur absolue des résidus standardisés"))
```

Nous constatons sur ce graphique que la dispersion des points ne semble pas varier au fur et à mesure que les valeurs ajustées augmentent.
La variance des points reste plutôt homogène, bien qu'il y ait quelques points qui ressortent de la masse.
Pour autant nous observons une tendance croissante dans [la moyenne des résidus standardisés]{style="color:red;"}, ce qui traduit une dispersion plus importante du taux de chômage annuel moyen lorsque la part d'une des variables explicatives augmente.
Il est probable qu'une ou plusieurs variables explicatives génèrent ce problème.

#### Correction de l'Heteroscedasticité

N'étant pas totalement confiant quant à l'homoscédasticité des résidus, nous décidons d'appliquer une correction de l'hétéroscédasticité.
Comme nous ne connaissons pas la source de ce problème, nous avons choisi d'appliquer la méthode de correction de White, qui revient à corriger la matrice de variance-covariance des paramètres du modèle :

```{r}
#fonction hccm pour recalculer la matrice de variance covariance avec différentes correction hc0, hc1, hc2, hc3, ...
#la correction hc0 correspond à la simple correction de white
cov_robuste_hc1 <- hccm(reg_backward, type="hc1") 
reg_robuste_hc1 <- coeftest(reg_backward, vcov = cov_robuste_hc1)

num_tab <- num_tab + 1
# Affichage des modèles avec le package stargazer
stargazer(reg_backward, reg_robuste_hc1,
  title=paste("Tableau", num_tab, ": Comparaison de l'estimation MCO et MCO correction WHITE"),
  type="text", 
  digits=3, 
  column.labels=c("MCO","MCO_White"),
  dep.var.labels.include = FALSE,
  model.numbers = FALSE,
  dep.var.caption="Variable dépendante : 'Taux de chômage annuel moyen'",
  model.names=FALSE)
```

Le tableau comparatif entre le modèle de Régression MCO classique et le modèle MCO corrigé pour l'hétéroscédasticité (MCO white) est essentiel, car il révèle l'impact de la violation de l'hypothèse fondamentale d'homoscédasticité sur l'inférence statistique.
Les estimations des coefficients ($\beta$) sont restées rigoureusement identiques pour toutes les variables, confirmant que l'hétéroscédasticité n'a pas introduit de biais dans les estimations des effets.
L'impact se concentre sur la précision des résultats : la correction MCO white a entraîné des ajustements des erreurs standards (situées sous les coefficients).
Mais ces ajustements se limitent au *logarithme du nombre de créations d'unités légales* et à *la constante*.

### Décorrélation des résidus

Dans un dernier temps, nous cherchons à démontrer la décorrélation des résidus, dernière hypothèse fondamentale sur les MCO.
Les problèmes d'autocorrélation concernent surtout les séries temporelles (ce qui n'est pas le sujet de notre étude), mais aussi les données spatiales.
En effet, il faut prendre en considération que les zones d'emplois voisines peuvent être reliées.
Nous nous devons donc de vérifier qu'il n'y a pas d'autocorrélation des résidus dans notre modèle.
Pour cela, nous effectuons le $test\ de\ Durbin-Watson$ : $H_0: les\ résidus\ ne\ sont\ pas\ autocorrélés\ \\ H_1: les\ résidus\ sont\ autocorrélés$

```{r}
dwtest(reg_backward)
```

Nous constatons le non-rejet de l'hypothèse nulle d'autocorrélation entre les résidus avec une $p_{value} = 0.1958$ supérieur au risque usuel de $α=5$% et $α=10$%.


**Globalement, notre modèle "log-log" avec sélection des variables vérifie la plupart des hypothèses fondamentales sur les résidus d'un modèle MCO (centrage, normalité, décorrélation). Bien que le test de Breusch-Pagan amène au non-rejet de l'hypothèse d'homoscédasticité des résidus, la faible confiance qu'il nous donnait nous a fait décider d'appliquer une correction par la méthode de White pour assurer l'homoscédasticité. Avec ce modèle MCO White, nous sommes assurés de la fiabilité des tests d'hypothèses et donc de l'interprétation des coefficients du modèle. Comme il n'était pas biaisé, ces interprétations restent les mêmes qu'effectuer plus tôt.**

## Analyses complémentaires

## Test de changement structurel

Dans ce test on veut savoir si l'effet du *nombre de création d'unités légales*, de *la part de la population dont le diplôme le plus élevé est issue du supérieur*, da *la part de la population dont le diplôme le plus élevé est le bac, le CAP ou le BEP*,de *la part des effectifs salariés du secteur primaire* et de *la part des effectifs salariés du secteur secondaire* changent si *la part des établissements de 10 salariés ou plus est supérieur à la moyenne ou pas*.
Pour cela, on va utiliser le $test\ de\ Chow$ : $H_0: les\ coefficients\ sont\ égaux\ d'un\ sous-modèle\ à\ l'autre\ \\ H_1: les\ coefficients\ ne\ sont\ pas\ égaux\ d'un\ sous-modèle\ à\ l'autre$

```{r}
don_sup_moyentr=don_final[don_final$P_etab10sal_supmoynatio_2023==1,]
don_inf_moyentr=don_final[don_final$P_etab10sal_supmoynatio_2023==0,]

modele_inf=lm(log(Taux_cho_annu_moy_2024) ~ log(Nb_Crea_ent_2024) + 
    P_popu_sup_2022 + P_popu_CAP_bac_2022 + P_eff_primaire_2023 + 
    P_eff_secondaire_2023, data = don_inf_moyentr)
modele_inf
summary(modele_inf)


modele_sup=lm(log(Taux_cho_annu_moy_2024) ~ log(Nb_Crea_ent_2024) + 
    P_popu_sup_2022 + P_popu_CAP_bac_2022 + P_eff_primaire_2023 + 
    P_eff_secondaire_2023 , data = don_sup_moyentr)
summary(modele_sup)

# Recuperation des SCR
scr_inf=sum(modele_inf$residuals^2)
scr_inf
scr_sup=sum(modele_sup$residuals^2)
scr_sup
scr_total=sum(reg_backward$residuals^2)
scr_total

#Recuperation des degré de liberté

ddl_n=reg_backward$df.residual-(modele_inf$df.residual + modele_sup$df.residual)
ddl_n

ddl_d=modele_inf$df.residual + modele_sup$df.residual
ddl_d

# Test de chow 
Fchow= ((scr_total-(scr_inf+scr_sup))/ddl_n)/((scr_inf+scr_sup)/ddl_d)
Fchow

p_value = pf(Fchow,ddl_n,ddl_d,lower.tail=FALSE)
p_value
```

Le test de Chow confirme l’existence d’une rupture structurelle majeure dans la modélisation du chômage selon la taille des établissements. Avec une statistique de test $F_{obs}=3,212$ et une $p_{value}=0.004581931$, nous rejetons l’hypothèse nulle. Il existe un changement structurel. L’impact des variables n’est donc pas identique selon que la zone possède une part d’établissements de plus de 10 salariés supérieure ou non à la moyenne.

L’examen des coefficients β révèle des divergences fondamentales : Dans les zones à faibles effectifs d’entreprises (*modèle_inf*), cette variable n’a aucun impact significatif ($p_{value} = 0,71$). À l’inverse, dans les zones à forte concentration de grands établissements (*modèle_sup*), elle devient très significative et négative ($β=−0,046$). Cela suggère que dans ces territoires, le poids du secteur primaire contribue fortement à réduire le chômage, un effet totalement absent dans l’autre groupe.

Sur ce qui concerne l’effet des diplômes, bien que l’effet soit négatif dans les deux cas, l’intensité est plus forte dans le *modèle_sup* ($β=−0,056$) par rapport au *modèle_inf* ($β=−0,033$). Cela veut dire que quand la part de la population ayant un diplôme supérieur augmente, alors le taux de chômage a tendance à baisser dans les zones d’emplois où la part des entreprises ayant 10 salariés ou plus est supérieur à la moyenne cela peut se traduire du fait que les grandes entreprises ont besoin des gens diplomé pour pouvoir organiser les activités.

Pour la création des unités légales, nous observons que les valeurs de β pour les 2 modèles sont proches (0,12 contre 0,14), indiquant que l’augmentation du nombre de créations d’entreprises accompagne paradoxalement une hausse du chômage à court terme, ce qui peut se traduire par l’effet du fait que la hausse des entreprises dans une zone d’emploi engendre une hausse de la demande d’emploi ce qui cause une hausse du taux de chômage à court terme.

En conclusion, la taille des établissements au sein d’un territoire modifie fondamentalement la manière dont les facteurs d’éducation et économiques impactent le chômage.

# **Conclusion générale et perspectives**

Afin d'expliquer les écarts de taux de chômage entre les zones d'emplois en France métropolitaine par des phénomènes socio-économiques, nous avons réalisé une étude économétrique. Plus précisément, nous avons tâché de réaliser une **R**égression **L**inéaire **M**ultiple sur le taux de chômage annuel moyen sur les 287 zones d'emplois de France métropolitaine pour étudier son lien avec 8 variables explicatives (revoir le tableau récapitulatif des variables). Après avoir effectué une analyse descriptive détaillée des variables (univariée et bivariée) qui nous a permis d'émettre quelques hypothèses sur le modèle à construire et sur la qualité de ses résultats (nuages de points dispersés laissant supposer un ajustement peu fort), nous avons pu construire notre modèle principal. Ou plutôt nos modèles, veillant à appliquer les hypothèses faites pendant la phase préparatoire. Pour nous assurer de la robustesse des résultats du modèle que nous avions choisi comme le plus pertinent, nous devions constater que les hypothèses fondamentales des MCO étaient vérifiées, et corriger en conséquence.

Au final, nous avons retenus un modèle "log-log" (voir **Tableau 4**), soit le passage au logarithme du *taux de chômage annuel et moyen* ainsi que du *nombre de créations d'unités légales*, ce afin d'atténuer l'influence des valeurs extrêmes sur les paramètres. Modèle "log-log" sur lequel nous avons effectué une sélection des variables afin de limiter les effets de la multicolinéarité, réduisant nos variables explicatives à $5$ :
$log(Taux.de.chômage_i) = \beta_0 + \beta_1 Nb.Crea.ent.2024_{i} + \beta_2 P.popu.sup.2022_{i}$
$+ \beta_3 P.popu.CAP.bac.2022_{i} + \beta_4 P.eff.primaire.2023_{i}$
$+ \beta_5 P.eff.secondaire.2023_{i} + \varepsilon_i$
Ce modèle présente un pouvoir explicatif convenable : $R^2=0.4204$, et des coefficients significativement non nuls (sauf pour *la part des effectifs salariés du secteur primaire* dont le test de Student amène au non-rejet de l'hypothèse de nullité du coefficient au risque $α=5$%). Ce modèle vérifie les hypothèses MCO de normalité, de centrage et de décorrélation des résidus, mais nous sommes peu confiants sur l'homoscédasticité des résidus, ce qui nous a amené à appliquer la correction de White pour nous assurer cette hypothèse MCO.

Ce modèle, nous permet de comprendre que les zones d'emplois dont *la part de la population non scolarisée de 15 ans ou plus dont le diplôme le plus élevé est issu du supérieur*, *la part de la population non scolarisée de 15 ans ou plus dont le diplôme le plus élevé est le bac, le CAP ou le BEP*, ou *la part des effectifs salariés du secteur secondaire* est plus élevé que dans d'autres zones d'emplois, leur taux de chômage est plus faible, toute chose égale par ailleurs. À l'inverse, et plus surprenant, une zone d'emploi ayant un nombre de créations d'unités légales plus élevé qu'une autre zone d'emploi, ne signifie pas un taux de chômage plus faible, mais un taux de chômage plus élevé. 
Cette dernière relation nous amène à supposer que notre modèle est largement perfectible, puisqu'il est probable qu'un taux de chômage annuel moyen élevé explique une création d'unités légales élevées (donc une erreur sur le choix de la variable explicative). Notre modèle serait donc biaisé par l'effet d'une causalité inversée. 
Aussi, le $R^2$, bien que nous le trouvons convenable, indique tout de même que 57.98% des variations du taux de chômage annuel moyen ne sont pas expliquées par notre modèle final. Ainsi, de nouvelles variables explicatives devraient être implémentées dans le modèle. Surtout que l'omission de certaines variables peu biaiser les coefficients d'autres variables explicatives. 

La prise en compte d'effets non linéaire autre que le logarithme devrait aussi être pris en compte, amenant à dépasser le cadre de la **R**égression **L**inéaire **M**ultiple. Nous avions notamment constaté (voir **figure 8**) que *la part de la population non scolarisée de 15 ans ou plus dont le diplôme le plus élevé est le bac, le CAP ou le BEP* présentait un effet non linéaire avec le taux de chômage annuel moyen.

Aussi, nous prenons en considération que le modèle est en partie biaisée par un choix de variables qui ignorent (en partie) l'année. Chercher à expliquer le taux de chômage annuel moyen de 2024 par une variable explicative de 2021 ne permet pas une régression précise, bien que nous supposons que la dynamique d'un phénomène ne change pas drastiquement d'une année à l'autre. Pour indication, ce choix de variables sans tenir compte de l'année de mesure tient au fait que ces données ne sont pas forcément disponibles pour une année recherchée. Enfin, des erreurs de mesure pourraient être à déplorer (un phénomène socio-économique peut ne pas être parfaitement mesuré), biaisant les estimateurs.


# Bibliographie - Source des données

-   <https://www.insee.fr/fr/statistiques/4805248#figure2_radio3>

-   <https://www.insee.fr/fr/statistiques/8376826?sommaire=8376908>

-   <https://www.insee.fr/fr/information/4652957>
