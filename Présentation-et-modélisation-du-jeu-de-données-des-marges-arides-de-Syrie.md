Rédaction : Emmanuelle Perrin (Archéorient CNRS) 02/12/2020 Compléments 30/09/2021 : EP, VA, FB

|Symbole|Fonction|
| - | - |
|![](https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/32/paint-brush.png)|Proposition de création de classes et de propriétés spécifiques pour la modélisation des jeux de données archéologique et l’interface avec le thésaurus.|
|![](https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/32/puzzle-piece.png)|Rappels sur le modèle CIDOC CRM.|
|![](https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/32/question-circle.png)|Questions sur la modélisation des données|
|![](https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/32/book.png)|Lien avec le thésaurus et la terminologie|

Les individus sont des aménagements et des structures hydrauliques, considérés comme des  unités archéologiques (UNAR) composantes d’un site archéologique. La notion d’unités archéologiques recouvre un type de structure hydraulique avec une attribution chrono-culturelle (datation). La classe **E22 Man Made Object** est utilisée pour les artefacts (objets fabriqués par l’homme et transportables) et la classe **E25 Man Made Feature** semble bien adaptée à la notion de « fait archéologique », considéré comme une « trace de l’activité humaine » non transportable. Le fait archéologique correspond à une structure identifiable d’un point de vue technique ou fonctionnel, par exemple un mur, un puits ou un canal. L’ensemble se place à un niveau supérieur au fait et permet de regrouper des faits qui ont fonctionné ensemble, par exemple un aqueduc, une maison, un atelier. Il est désigné par la classe **C17 Built Work** de l’ontologie HistDMI. Enfin la classe **C13 Geographical Place**, de la même ontologie, est utilisée pour décrire les sites archéologiques.

30/09/2021 : les individus du tableau **ne sont pas des unités archéologiques** mais des propositions de type et de datation. Ainsi un même objet situé sur un même site peut être décrit par plusieurs lignes. On considère que plusieurs individus ayant le même identifiant de site archéologique (colonne J) et la même appellation à gauche de la virgule (colonne C) est un objet unique.

Par ailleurs un même individu peut avoir deux types différents (ex ligne 408 : bassin ou birkeh) et un même identifiant peut regrouper deux individus (ex ligne 745 : birket et citerne)

Par ailleurs, la colonne C regroupe trois grands "types" d'individus  définis dans la colonne AC : "hydraulique" (puits, citernes, mares,  bassins, etc.), "bâtiment" (agglomération, enceinte, forteresse, tour,  etc.) dans lesquels se trouve une structure hydraulique et "occupation  indéfinie". Est-ce que toutes ces données relèvent de la classe crm:E24 ?  Ou bien faut-il trier selon la colonne AC entre les structures  hydrauliques en crm:E24  et les bâtiments en sdh:C17 (Built work) ?

Travail préliminaire : regrouper ces individus et créer à la volée des identifiants pour chaque objet unique repéré. Puis voir les propriétés de ces objets.

Proposition : utiliser Prov-O (https://www.w3.org/TR/prov-o/) pour documenter la provenance des informations des objets uniques. (ex : Objet id obj1 provient de la concaténation de plusieurs individus avec leur id propres).

Espaces de noms utilisés : crm:CIDOC CRM 6.2 ; sdh:SDHSS ongoing

**Colonne A**

- Nom du programme de recherche.

|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|S19 Encounter Event|P14 carried out (performed)|E39 Actor|
|S19 Encounter Event|P21 had general purpose (was purpose of)|E55 Type|

Comment exprimer le cadre que forme un projet de recherche  ? Peut-on passer par E21 had general purpose (was purpose of) 

Commentaire VA : Je propose qu'on traite cette colonne comme une métadonnée et non une propriété des individus décrits : « le programme de recherche qui a permis de découvrir les unités archéologiques » (E74 Group)

**Colonne B**

- identifiant de l'unité archéologique (UNAR) (après travail préliminaire de regroupement des objets). E24 Physical Man-Made Thing



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|E24 Physical Man-Made Thing (validation 20210930)|P48 has preferred identifier (is preferred identifier of)|E42 Identifier|
Voir cas particuliers dans les individus comme « mare ».

**Colonne C**

- Appellation de l'unité archéologique associé à une datation

HisArc – jeu de données des marges arides de Syrie |3



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|E41 Appellation|P1 identifies|E24 Physical Man-Made Thing|
Commentaire VA : J'ai l'impression qu'il s'agit ici plutôt d'un type que d'une appellation accompagnée d’une datation de l’objet. Cette colonne devra probablement être scindée en deux et sera utilisée pour repérer les objets uniques.

À gauche de la virgule :



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|E55 Type|P2 is type of|E24 Physical Man-Made Thing|
![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.007.png) À droite de la virgule : information reprise dans les colonnes T à W.

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.008.png) À gauche de la virgule : information reprise dans le type de structure hydraulique, colonnes AH à BU

**Colonne D**

- Localisation de l'unité archéologique



|*~~Sujet~~*|*~~Prédicat~~*|*~~Objet~~*|
| - | - | - |
|~~Classe (Entité)~~|~~Relation (Propriété)~~|~~Classe (Entité)~~|
|~~crm:E24 Physical Man-Made Thing~~|~~P108 has produced (was produced by)~~|~~E12 Production~~|
|~~E12 Production~~|~~P6 took place at (was place of)~~|~~C13 Geographical Place~~|
|~~C13 Geographical Place~~|~~P1 is identified by~~|~~E41 Appellation~~|
|~~C13 Geographical Place~~|~~P20 has geographical place type~~|~~C14 Geographical Place Type~~|
~~**Thésaurus :** Sites et subdivisions des sites archéologiques comme Geographical Place Type.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.009.png)![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)~~

Décision 20210930 : On utilise sdh:C15 Geographical Location. Contenu de la colonne E41 Appellation.



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E41 Appellation|crm:P1 identifies|sdh:C13 Geographical Place|
|sdh:C13 Geographical Place|sdh:P15 was place of|sdh:C15 Geographical Location|
|sdh:C15 Geographical Location|sdh:P17 was location of|crm:E24 Physical Man-Made Thing|
**Colonne E**

HisArc – jeu de données des marges arides de Syrie |4

- Toponyme du site avec une transcription simplifiée (c'est le nom de référence utilisé pour les cartes issues du SIG). E41 Appellation



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E41 Appellation (E)|crm:P139 has alternative form|crm:E41 Appellation (D)|
|crm:E41 Appellation (D)|crm:P1 identifies|sdh:C13 Geographical Place|
Puis lien vers E24 comme colonne D.

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.011.png) **Colonne F**

- Localisation dans une zone bioclimatique



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P2 has type (is type of)|E55 Type|
Comment exprimer la localisation dans une zone bioclimatique  ? Faut-il passer par E55 Type ?![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.003.png)

**Thésaurus :** zones bioclimatiques![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)

Commentaire VA : voir quelle classe pourrait le mieux convenir à une zone bioclimatique. Notons aussi que tous les objets du corpus sont situés dans la même zone bioclimatique.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.012.png)

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.013.png) Commentaire EP : à indiquer dans les métadonnées ?

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.013.png) **Colonne G**

- Localisation du site dans un pays



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P89 falls within (contains)|C13 Geographical Place (pays)|
|C13 Geographical Place (pays)|P20 has geographical place type|C14 Geographical Place Type|
|C13 Geographical Place (pays)|P1 is identified by|E41 Appellation|
|C13 Geographical Place (pays)|P48 has preferred identifier (is preferred identifier of)|E42 Identifier|
P89 falls within (contains) : This property identifies an instance of E53 Place that falls wholly within the extent of another E53 Place. It addresses spatial containment only, and does not imply any relationship between things or phenomena occupying these places.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.002.png)

HisArc – jeu de données des marges arides de Syrie |5

Commentaire VA : On ne peut pas utiliser crm:P89 avec sdh:C13. Voir quelle propriété et quelle classe (Territory ?) utiliser pour représenter l'imbrication territoriale.

Comment exprimer les emboîtements d'échelle, l'inclusion d'espaces les uns dans les autres? La propriété P89 falls within (contains) est-elle adaptée![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.003.png) ?

Peut-on indiquer un URI dans la classe E42 Identifier (par exemple URI IdRef ou Opentheso) ?

VA : a priori oui.

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.014.png) **Colonne H**

- Localisation du site dans une subdivision administrative (gouvernorat)



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P89 falls within (contains)|C13 Geographical Place (gouvernorat)|
|C13 Geographical Place (gouvernorat)|P20 has geographical place type|C14 Geographical Place Type|
|C13 Geographical Place (gouvernorat)|P1 is identified by|E41 Appellation|
|C13 Geographical Place (gouvernorat)|P48 has preferred identifier (is preferred identifier of)|E42 Identifier|
Commentaire VA : Idem colonne G. Commencer l'imbrication au plus faible niveau : ville appartient à gouvernorat appartient à pays. Voir s’il est plus pertinent d’exprimer l’imbrication par le modèle (ce qui permet de gérer la temporalité) ou par le thésaurus.

Note : il s’agit de la localisation au moment de la découverte. L’année de fouille est indiquée dans l’identifiant utilisée colonne K.

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.015.png) **Colonne I**

- Localisation du site dans une subdivision administrative (district)



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P89 falls within (contains)|C13 Geographical Place (district)|
|C13 Geographical Place (district)|P20 has geographical place type|C14 Geographical Place Type|
|C13 Geographical Place (district)|P1 is identified by|E41 Appellation|
|C13 Geographical Place (district)|P48 has preferred identifier (is preferred identifier of)|E42 Identifier|
**Colonne J**

HisArc – jeu de données des marges arides de Syrie |6

- identifiant du site archéologique dans la base PaléoSyr. On identifie les individus définis par l’appellation de la colonne D. E42 Identifier



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E42 Identifier|crm:P48 is preferred identifier of|sdh:C13 Geographical Place (D)|
**Colonne K**

- identifiant du site archéologique dans la base Marges arides



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|E42 Identifier|P48 has preferred identifier (is preferred identifier of)|C13 Geographical Place (site)|
Une entité peut-elle avoir plusieurs identifiants  ? VA : Oui autant que nécessaire

**Colonnes L et M**

- morphologie du site archéologique

En plus des sites traditionnels avec des vestiges architecturaux identifiables, la base recense des sites identifiées par des « indices de site » (concentration de matériel céramique et/ou lithique, présence de blocs architecturaux) et des aménagements isolés, indépendant de tout habitat : excavation et abris sous roche, installations hydrauliques.

Les colonnes L et M donnent à la fois des informations sur la typologie des sites et les matériaux employés :

1. Indice de site 
1. Concentration matériel lithique 
1. Concentration matériel céramique

1.04. Eléments architecturaux

2. Terre dominante 
2. Tell + ville basse 
2. Tell bas
2. Ensemble de buttes basses
6. Tell
6. Tell + site au pied
3. Pierre dominante 

3.01 Tell haut

3. Murs conservés hors sol 
3. Murs arasés 
6. Tell
6. Tell + site au pied
4. Matériaux mixtes 
2. Tell bas
2. Murs visibles, arasés, hors sol 

HisArc – jeu de données des marges arides de Syrie |7

4. Ensemble de buttes basses
5. Cavité /excavation 

5.01. Abri(s) sous roche 

5.03. Excavation 

6.00. Hydraulique hors site



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P45 consists of (is incorporated in)|E57 Material|
|C13 Geographical Place (site)|P2 has type|E55 Type|
Création d’une classe Archeological Site Type et d’une propriété has archeological site type![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.001.png) ?

**Thésaurus :** vocabulaire des typologies de site et des matériaux.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)

Commentaire VA : À discuter. Pour moi il s'agit d'un type, L étant le concept parent de M. Il me semble difficile de dire qu’une instance de C13 consiste en un matériau, cela voudrait dire que l’intégralité du lieu est constitué de ce matériau.

**Colonnes N et O**

- Surface et hauteur du site. E60 Number, valeur de la dimension.



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P39 measured (was measured)|E16 Measurement|
|E16 Measurement|P40 observed dimension (was observed in)|E54 Dimension|
|E54 Dimension|P91 has unit (is unit of)|E58 Measurement Unit|
|E54 Dimension|P90 has value|E60 Number|
|E54 Dimension|P2 has type (is type of)|E55 Type|
|E16 Measurement|P4 has time-span (is time-span of)|E52 Time-Span|
Proposition VA :



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E60 Number|crm:P90 is value|crm:E54 Dimension|
|crm:E54 Dimension|crm:P43 is dimension of|sdh:C13 Geographical Place|
|E54 Dimension|P91 has unit (is unit of)|E58 Measurement Unit|
|E54 Dimension|P90 has value|E60 Number|
|E54 Dimension|P2 has type (is type of)|E55 Type|

HisArc – jeu de données des marges arides de Syrie |8

Le mesurage est un événement qu’il faut lui-même dater.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.002.png)

Comment exprimer la dimension mesurée (surface, hauteur, etc.) ? par le type E55 ? VA : au plus simple oui.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.003.png)

**Thésaurus :** vocabulaire des dimensions de l’espace et des unités de mesures (système international d’unité  ISO 80000-1:2009).![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.016.png) 20211013 : Marie-Odile confirme que l’unité de surface est l’hectare

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.017.png)

**Colonne P**

- Document ou méthode ayant servi à obtenir les coordonnées géographiques du site.



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P70 documents (is documented in)|E31 Document|
|E31 Document|P2 has type (is type of)|E55 Type|
|E65 Creation|P94 has created (was created by)|E31 Document|
|E65 Creation|P32 used general technique (was technique of)|E55 Type|
|E65 Creation|P4 has time-span (is time-span of)|E52 Time-Span|
Types de documents : photo aérienne, photo satellite, Google Earth Technique : GPS

**Thésaurus :** typologies des documents, méthodes de l’information géographique. Commentaire VA : Il s'agit d'une métadonnée.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)

**Colonne Q**

- Méthode archéologique utilisée pour découvrir le site



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|O19 has found object (was object found by)|S19 Encounter Event|
|S19 Encounter Event|P2 has type (is type of)|E55 Type|

HisArc – jeu de données des marges arides de Syrie |9

Création d’une classe Archeological Techniques Type et d’une propriété has  archeologica l technique type  ? ![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.018.png)

Commentaire VA : Il s'agit d'une métadonnée.

**Colonne R**

- Sites déjà documentés (prospections anciennes ou fouilles)



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|C13 Geographical Place (site)|P70 documents (is documented in)|E31 Document|
|E31 Document|P2 has type (is type of)|E55 Type|
|E65 Creation|P11 had participant (participated in)|E39 Actor|
|E65 Creation|P4 has time-span (is time-span of)|E52 Time-Span|
Commentaire VA : Il s'agit d'une métadonnée. **Colonne S**

- Visibilité de l'unité archéologique (enfouie, élévation, disparue). ll s’agit de la condition de l’objet (et non du site) au moment de la découverte. E3 Condition State



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E3 Condition State|crm:P44 is condition of|crm:E24 Physical Man-Made Thing|
|E3 Condition State|P2 has type (is type of)|E55 Type|
|E3 Condition State|P4 has time-span (is time-span of)|E52 Time-Span|
Description de l’état à un moment donné, donc à dater.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.002.png)

Proposition 

HisArc – jeu de données des marges arides de Syrie |10

**Colonnes T, U, V, W**

- Datation de l’unité archéologique (périodes historiques)



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E24 Physical Man-Made Thing|P108 has produced (was produced by)|E12 Production|
|E12 Production|P4 has time-span (is time-span of)|E52 Time-Span|
|E52 Time-Span|P78 is identified by (identifies)|E49 Time Appellation|
|E49 Time Appellation|P48 has preferred identifier (is preferred identifier of)|E42 Identifier|
Atelier PHN du 16/06/20202 : utilisation possible de la classe E4 Period, qui associe des phénomènes culturels à un lieu et à une époque..![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.002.png)

Peut-on indiquer un URI dans la classe E42 Identifier (par exemple URI PeriodO ou Chronontology) ?![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.003.png)

VA : Toutes les entités peuvent recevoir un identifiant, mais il est préférable d’utiliser Opentheso pour cela.

**Thésaurus :** périodisation et chronologie archéologiques . Alignement![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)[ PeriodO](https://client.perio.do/?page=backend-home&backendID=web-https%3A%2F%2Fdata.perio.do#p%2FCanonical%2F=%7B%7D) et/ou [Chronontology.](https://chronontology.dainst.org/)

Proposition VA :



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E4 Period|crm:P117 includes|crm:E12 Production|
|crm:E12 Production|crm:P108 has produced|crm:E24 Physical Man-Made Thing|
![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.014.png) La relation doit être faite vers la période la plus précise  (colonne W), le reste des relations étant de

l'ordre du thésaurus. Le time-span de la période n’est pas indiqué dans le tableau.

**Colonnes X et Y** 

HisArc – jeu de données des marges arides de Syrie |11

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.019.png) — Datation de la période historique ~~l’unité stratigraphique~~ (Before Present).



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E24 Physical Man-Made Thing|P108 has produced (was produced by)|E12 Production|
|E12 Production|P4 has time-span (is time-span of)|E52 Time-Span|
|E52 Time-Span|P82a begin of the begin|E61 Time Primitive|
|E52 Time-Span|P82b end of the end|E61 Time Primitive|
Commentaire VA : Que date-t-on ici ? La production ? La couche stratigraphique ? Dans le 2e cas, on peut considérer que le time-span de la production est inclus dans celui de la couche stratigraphique. Il n’est pas utile d’utiliser les begin et end, un time-span peut être constitué d’un intervalle de temps.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.020.png)

Commentaire EP : les datations sont celles de la période. Ces indications concernent plutôt le thésaurus![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.021.png)

**Colonnes Z et AA** 

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.022.png) — Datation de la période historique ~~l’unité stratigraphique~~ (Before Christ ou Anno Domini).



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E24 Physical Man-Made Thing|P108 has produced (was produced by)|E12 Production|
|E12 Production|P4 has time-span (is time-span of)|E52 Time-Span|
|E52 Time-Span|P82a begin of the begin|E61 Time Primitive|
|E52 Time-Span|P82b end of the end|E61 Time Primitive|
Commentaire VA : a priori il faut utiliser un type de time-span pour indiquer quelle échelle de temps est utilisée.

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.008.png) **Colonne AB**

- Niveaux de  fiabilité des datations (fiable, incertain, douteux)

Le CIDOC CRM ne permet pas de modéliser l’incertitude. L’expression de la fiabilité et de la qualité des données nécessiterait d’utiliser une autre ontologie comme ![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.003.png)P[ROV-O.](https://www.w3.org/TR/prov-o/)

HisArc – jeu de données des marges arides de Syrie |12

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.019.png) **Colonnes AC, AD, AE, AF, AG** 

- Type de structure associée à la structure hydraulique (bâtiment, architecture militaire, fossé, aménagement hydraulique, indéterminé).



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E24 Physical Man-Made Thing|P46 is composed of (forms part of)|C17 Built Work|
|C17 Built Work|P2 has type (is type of)|E55 Type|
Création d’une classe Archeological Built Work Type et d’une propriété has  archeological built work type  ? ![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.018.png)

**Thésaurus :** faits et ensembles archéologiques.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)

Commentaire VA : Il n'est peut-être pas utile de passer par Built Work ou alors on considère que nos individus sont tous des Built Work (voir aussi crm-dig:B1, sous classe de crm:E24).

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.023.png) **Colonnes AH, AX, BD, BH, BO** 

- Fonction de la structure hydraulique.



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E24 Physical Man-Made Thing|P101 had as general use (was use of)|E55 Type|
**Thésaurus :[ Approvisionnement en eau ](https://thesaurus.mom.fr/opentheso/?idc=44805&idt=25)**.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)

![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.024.png) **Colonnes AI à BU** 

- Type de la structure hydraulique.



|*Sujet*|*Prédicat*|*Objet*|
| - | - | - |
|Classe (Entité)|Relation (Propriété)|Classe (Entité)|
|crm:E24 Physical Man-Made Thing|~~P101 had as general use (was use of)~~P2 has type|E55 Type|
![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.025.png)

Commentaire VA : Distinguer entre l'usage et le type. Certaines colonnes sont des dimensions.

Création d’une classe Archeological Man Made Feature Type et d’une propriété has archeological man made feature Type  ? ![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.018.png)

HisArc – jeu de données des marges arides de Syrie |13

Création d’une classe Archeological Man Made Object Type et d’une propriété has archeological man made object Type  ? 

**Thésaurus :[ Structures hydrauliques](https://thesaurus.mom.fr/opentheso/?idc=44390&idt=25)**.![](Aspose.Words.b5fd7956-d3eb-4802-9a31-11def440e962.010.png)