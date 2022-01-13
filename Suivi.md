# Suivi du projet


## Objectif

Pour répondre aux problématiques posées et après avoir tenu compte des critiques formulées par la peer-review et des remarques de l'encadrant, nous avons opté pour la construction d'une page contenant 4 visualisations.

D'abord, on peut sélectionner un profil parmi  3 pour 2 utilisateurs différents : "Hana", "Tarik" et "together" qui est le profil commun aux utilisateurs lorsqu'ils visionnent ensemble.


- ***Visualisation 1*** (*centrale*) : représentation du temps de visionnage par utilisateur. Utilisation d'un "*calendar chart*". Cette visualisation permet de distinguer les jours de l'année durant lesquelles l'utilisation de la plateforme a été plus ou moins importante pour l'utilisateur sélectionné. Plus la couleur est foncée, plus le temps de visionnage est élevé. On intégrera également un tooltip pour détailler les contenus visionnés chaque jour.
- ***Visualisation 2*** : représentation de la répartition du temps de visionnage par appareil pour chaque utilisateur et la distinction film/série. Utilisation de *pie-chart*. 
- ***Visualisation 3*** : représentation du temps de visionnage hebdomadaire cumulé par les utilisateurs. Utilisation d'un *stacked area chart*.
- ***Visualisation 4*** : représentation des contenus visionnés par les utilisateurs pour mettre en avant les contenus communs et les différences. Utilisation d'un *bubble chart*. la taille de la bulle est proportionnelle à la durée de visionnage. Nous utiliserons une palette de couleur pour distinguer les différents profils.

![Esquisse objectif](./img/esquisses/esquisse-objectif.png)

## Suivi

#### 21-12-2021
Première ébauche de la visualisation centrale. Les données ont été traitées de façon à construire une matrice d'adjecence. Le code du TP4 a servi de base pour avoir un premier affichage des carrés.  
![2021-12-21](./img/avancees/2021-12-21.png)

#### 25-12-2021
- La première visualisation est désormais très avancée. De petites améliorations stylistiques ont été réalisées, mais on peut désormais changer de profil (bouton radio) et l'ajout des labels (jours, semaines) a été effectué.
- Première version de la visualisation 2 permettant de représenter la répartition du temps de visionnage par utilisateur.
Cependant, l'idée d'ajouter la répartition film/série est abandonnée. En effet, l'information n'est pas contenue dans les données fournies par la plateforme *Netflix*. De plus, certains films sont nommés "FILM chapitre N", ce qui rend la distinction difficile. 
![2021-12-25](./img/avancees/2021-12-25.png)

#### 30-12-2021
Ajout de la visualisation 3 permettant de représenter le temps de visionnage hebdomadaire sous la forme d'un *stacked area chart*.
![2021-12-30](./img/avancees/2021-12-30.png)

#### 31-12-2021
Première ébauche de la visualisation 4 permettant de représenter les contenus visionnés par chacun des profils en tenant compte du temps de visionnage. Nous nous sommes inspirés du code présent sur le site [Observable](https://observablehq.com/@d3/bubble-chart). Cependant, la palette utilisée est ordinale et donc attribue une couleur différente à chaque profil ("Hana","Tarik","Together"). Or, il existe des contenus visionnés par les deux utilisateurs et cette information se trouve dans chacun de leur profil séparemment. Le résultat de l'affichage est donc deux bulles de tailles et couleurs différentes (si temps de visionnage différent) avec le même contenu. Une adaptation du code est envisagée pour permettre la cohérence de la visualisation.
![2021-12-31](./img/avancees/2021-12-31.png)

#### 01-01-2022
Pour apporter une solution au problème expliqué précédemment, nous avons réalisé un pré-traitement des données de visionnage. Nous avons regroupé les contenus visionnés à la fois par les deux profils ("Hana" et "Tarik") et le profil "Together" et nous leur avons attribué une valeur réelle comprise entre [0, 1]. Si un film/série est visionné(e) uniquement par "Hana", la valeur attribué est 0. Si c'est uniquement visionné par le profil "Tarik" la valeur est 1, sinon la valeur est entre  0 et 1 selon la durée de visionnage des deux profils.
Nous avons également ajouté un tooltip pour afficher la durée totale de visionnage.
![2022-01-01](./img/avancees/2022-01-01.png)

#### 06-01-2022
Réorganisation de la page. Beaucoup d'améliorations sont notables : harmonisation des couleurs, modifications de styles, etc. On se rapproche de l'esquisse et de l'objectif. 
![2022-01-06](./img/avancees/2022-01-06.png)


#### 08-01-2022
Version avancée
- Ajout d'une légende pour la visualisation 1
- Ajout d'un texte "X heures" pour la visualisation 2
- Ajout de texte, de titre, du footer. 
![2022-01-08](./img/avancees/2022-01-08.png)


#### 12-01-2022
Version après démo qui tient compte des remarques de l'encadrant:
- "Both" renommé "Together" pour plus de clarté
- Retrait des cadres et réecritures et des titres
- Modification de la légende la visualisation 1
![2022-01-12](./img/avancees/2022-01-12.png)

