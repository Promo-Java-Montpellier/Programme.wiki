## Objectif : 
**Etre capable d'interroger une source de données externe et la mettre en forme dans du HTML**
**Etre capable de tavailler en autonomie en situation d'enteprise**

## Compétences du référentiel travaillées cette semaine:
* Maquetter une application
* Réaliser une interface statique et adaptable
* Développer une interface utilisateur web dynamique


## Rendus : 
Cette semaine vous devrez impérativement rendre un travail individuel. Bien entendu, cela n'empêche pas la collaboration et l'entre-aide entre vous.
Tous les soirs avant 17h nous envoyer par mail le ppp de la journée.

### lundi

**Objectif de la journée : Préparer l'interaction entre Javascipt, Html et css via le DOM** 

Vous avez déjà acquis nombre de ces connaissances de base avec java et vous allez pouvoir les appliquer dans le javascript.
Reportez-vous au repo du JS dans le Github

#### Consignes :
Pour cette journée: 
* Créer une maquette avant de coder : Regarder [themovieDB](https://www.themoviedb.org) pour vous inspirer.
* Vous devrez préparer le template HTML avec une liste de films.
* Vous aurez à construire une structure de données en JS
* Apprendre à la manipuler au travers de quelques exercices.

#### Compétences à acquérir, renforcer et utiliser pour réussir à atteindre l'objectif :
* Savoir découper son travail en petits pas. Utiliser les post it ou autres éléments que vous connaissez
* Savoir choisir la bonne mise en forme pour une liste en html (ul/li ou tableaux ou flexbox ou gridcss)
* Connaître les types de données en JS et savoir déclarer des variables avec des valeurs de différents types [Data Types](https://www.w3schools.com/js/js_datatypes.asp) 
* Savoir créer des structures plus complexes de données, (des listes d'entiers, d'objets, de string, un objet contenant du texte, des entiers, des dates)
* Créer un [objet avec un litéral (initialisateur)](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Opérateurs/Initialisateur_objet)
* Accéder aux [propriétés d'un objet](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Utiliser_les_objets)    
* Savoir faire des boucles sur les listes avec les [méthodes de l'objet tableau](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array), notamment avec [forEach](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/forEach) 
    
#### Exercices :
* Créer le template contenant la liste de films avec les données suivantes
   * Un titre
   * Acteurs
   * L'année de sortie
   * Le synopsis
* Créer la structure de données en JS
* Afficher tous les titres de la liste
* Ajouter une propriété 'entrées' (le nombre d'entrées au box office) et [filtrer](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/filter) les films ayant plus de 1000 entrées 
* Calculer la somme de toutes les entrées des films [array.reduce](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/reduce)
* Calculer la somme de toutes les entrées des films de plus de 1000 entrées -> filter + reduce


#### A rendre le soir même
* ppp de la journée (impérativement)
* Le template Html affichant une liste de films
* La struture de données représentant la liste des films
* Les exercices Javascript sur la manipulation de la liste de films

### Mardi
#### Objectif : Intéraction HTML/JS

#### Consignes :
Pour cette journée: 
* Vous travaillerez en autonomie.
* Vous devrez utiliser le template html et la stucture de données préparés la veille.
* Vous devez mettre à jour et synchroniser la liste de film dans le HTML à l'aide du Javascript.

#### Compétences à acquérir ou renforcer et utilser pour réussir à atteindre l'objectif :
* Découvrir le DOM : DOM Document Objet Model
* Ajouter un élément dans le html via du javascript
* Utiliser une librairie pour faciliter ces opérations
* savoir ajouter une librairie tierce dans un projet

#### Exercices :
* Intéraction DOM/JS/HTML/CSS
* Créer une nouvelle page dynamique en remplacer la liste des films dans le template html par un remplissage effectué par du javascript en utilisant tous les films de la structure de données.
* Rajouter des films en début de liste
* Rajouter un titre avant la liste de film
* Rajouter un Copyright après la liste de film

### Que fait le InsertAdjacenText ?
( https://developer.mozilla.org/fr/docs/Web/API/Element/insertAdjacentText)

#### Exercices
* Ajouter un id au span copyright
* Ajouter un @ au tout début de la phrase
* Ajouter le nom de la société à la fin de la phrase
* Comment l'écrit-on entre des balises ?
* Rajouter une balise H2 avec un id avant les films

### Intéraction avec le CSS
#### Mettre le sous titre en couleur
(https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model/Using_dynamic_styling_information)
(https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/style)
(https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference)
* Cibler le sousTitre en l'afficher en rouge
* Transformer le curseur en main au passage sur l'élément
* Colorier l'élément au passage de la souris 

### Bonus
#### Interactions avec la souris
* Rajouter des actions quand on click sur le sousTitre avec une alerte
* Ouvrir une page web quand on clique sur le copyright
(https://developer.mozilla.org/en-US/docs/Web/API/Window/open)

#### Rendu :
* ppp de la journée (impérativement) 
* la page html dynamique  

### Mercredi
#### Objectif : Intégrer une liste venant d'une source de données externe

#### Consignes :
Pour cette journée: 
* Vous devrez utiliser la page dynamique.
* Vous devez savoir interagir avec des services de données externe.

#### Compétences à acquérir ou renforcer et utiliser pour réussir à atteindre l'objectif :
* Qu'est-ce qu'une [API](https://www.agencedebord.com/api-definition-utilisation/) ? 
Utiliser une API permet donc d’utiliser un programme existant plutôt que de le re-développer. C’est donc un grand gain de temps à la clé.
* Découvrir [TheMovieDB](https://www.themoviedb.org/?language=fr-FR) et son [API](https://www.themoviedb.org/documentation/api?language=fr-FR)
* Récupérer une clé pour pouvoir utiliser le service
* Utiliser Postman pour requêter le service
* [Postman à quoi ça sert]()https://blog.ippon.fr/2015/01/30/postman-le-client-pour-api-web-qui-vous-fera-oublier-les-autres/
* Savoir faire une requête Ajax en JavaSrcipt natif et récupérer les données
* Savoir utiliser une librairie tierce pour faciliter la récupération des données

#### Exercices
* Rajouter l'image du film
* Créer une page pour afficher le détail d'un film
* Créer des liens sur les films de la liste pour les lier au détail d'un film
* Créer une page pour afficher le détail d'un acteur
* Créer des liens sur les acteurs dans la page détail film vers la page détail acteur

### Bonus


* Utiliser La librairie JQuery et remplacer tout le code natif 
    * pour effectuer la requête ajax
    * pour effectuer les intéractions avec le DOM (afficher la liste de film,...)
 
#### Rendu :
* ppp de la journée (impérativement) 
* La page html dynamique

### Jeudi
#### Objectif : Intégrer vos pages créées dans un site 
Contexte : Création d'une FILMOTHEQUE, un site de gestion de film. 

#### Consignes :
* Créer de nouvelles fonctionnalités 
* Créer un menu pour lier les pages
* Améliorer le visuel de votre application.

#### exercices :
* Présenter le détail d'un film
* Présenter la filmographie d'un acteur 
* Effectuer une recherche de film
* Créer un menu pour lier les pages
* Embellir la présentation

#### Rendu :
* ppp de la journée (impérativement) 
* Votre site avec ses nouvelles fonctionnalités...

### Vendredi

#### Présentations de chaque projet et debriefing
