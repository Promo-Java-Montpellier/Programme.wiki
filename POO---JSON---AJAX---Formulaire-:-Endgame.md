# Semaine du 29 avril
## Objectifs 
* Revoir vite fait la programmation orientée objet
* Voir tout ce qui nous manque pour le front-end

## Déroulé de la semaine
* Lundi/Mardi : Laurent
* Mercredi : férié
* Jeudi/Vendredi : Thomas

## Lundi
### Flashback
Récap sur les exos JS/jQuery, correction.

### Les bases de Js
* [Au cas où, on reprend du début.](http://jstherightway.org/)
* [Edabit est ton ami](https://edabit.com/)
* [S'améliorer avec Js](http://developer.telerik.com/featured/leveling-up-your-javascript/)

### Programmation Orientée Objet : 
Vous avez déjà abordé la POO, notamment avec Java.     
Avec Javascript, la logique reste à peu près la même.   
Ca reste un paradigme de programmation très utile mais la syntaxe avec JS en natif est lourde.    
Jetez-y un oeil, ça vous sera utile pour écrire du code propre.     
Comme pour beaucoup d'aspects de JS, ES6 vous facilitera grandement la vie. #teasing    

#### Le plein de liens
* [Introduction sur MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Introduction_%C3%A0_JavaScript_orient%C3%A9_objet)
* [Grafikart : POO en Js](https://www.grafikart.fr/tutoriels/javascript/poo-javascript-object-466)
* [Le chapitre POO dans Eloquent Javascript](http://fr.eloquentjavascript.net/chapter8.html)
* [POO, prototype et Js](http://sebastien-dupire.info/faire-de-la-poo-avec-javascript.html)
* [Prototypage et héritage](http://blog.xebia.fr/2013/06/10/javascript-retour-aux-bases-constructeur-prototype-et-heritage/)

### Exercices
#### Exercice 1 : chrono
Créez une classe Chrono avec :

* une méthode start()
* une méthode pause()
* une méthode stop()
* une propriété currentTime    

* Indices : 
    * [setTimeout](https://developer.mozilla.org/fr/docs/Web/API/WindowTimers/setTimeout)
    * [setInterval](https://developer.mozilla.org/fr/docs/Web/API/WindowTimers/setInterval)
* Bonus : Mesurer le temps que met le chrono pour écouler 5 min. Même chose pour 10 min. Comment réduire l'écart entre le temps affiché et le temps réel? 

## Mardi
### Kata : développer un nombre
* Rédigez une fonction expandedForm qui écrive un nombre sous sa forme développée.
* **Exemple **: 

        expandedForm(12); // Should return '10 + 2*1'
        expandedForm(42); // Should return '4*10 + 2*1'
        expandedForm(70304); // Should return '7*10000 + 3*100 + 4*1'   

### Le scope en javascript
* [JS : the good parts](http://gnab.github.io/js-workshop/#1)
* [MDN : Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
* [MDN : Variable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var)
* [MDN : Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

##### Exercice live


     # scope1.js
     var x = "hello";

     function l(){
         console.log(x);
     }
     l();

     # Que donne "node scope1.js"?

     # scope2.js
     var x = "hello";

     function l(){
         x = "bye";
         console.log(x);
     }

     l();

     # Que donne "node scope2.js"?

     # scope3.js
     var x = "hello";

     function l(){
         x = "bye";
     }

     console.log(x);
     l();
     console.log(x);

     # Que donne "node scope3.js"?


### JSON, comment ça marche?
![Jason?](http://static1.comicvine.com/uploads/original/13/135089/5440740-9779688409-39705.jpg)
Non, pas lui.
* JSON est une syntaxe pour sérialiser des données. En français, ça permet de stocker des données dans un fichier qui ressemble à du texte. Ainsi, fini de caler vos données en dur dans le Js (youpi!). L'indentation est facultative mais c'est mieux quand c'est lisible. Exemple : 

        {
          "name": "test",
          "description": "Ici, on teste JSON",
          "keywords": ["JSON", "test"],
          "memo": {
            "day": "23012017",
              "lieu": "salle de formation"
          }
        }

* Dans javascript, on a même un objet spécialement pour ça : JSON (hé oui). Dans celui-ci, deux méthodes principalement vont nous intéresser : 

    * JSON.parse() : transforme du JSON en éléments lisibles par javascript.
    * JSON.stringify() : convertit depuis javascript en JSON. 

* Et pour l'instant, c'est tout ce dont vous aurez besoin.  

#### Quelques liens pour la forme 
* [MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Avec un exemple, c'est plus simple](https://www.mkyong.com/javascript/how-to-access-json-object-in-javascript/)
* [Un outil parmi d'autres, à vous de trouver celui qui vous convient le mieux](https://jsoncompare.com/#!/simple/)

## Jeudi
### Randori
* Créez une fonction diffBig2() telle que : 
diffBig2([10, 5, 2]) = 10-5 = 5
* La fonction, en partant d'une liste de nombres, renvoie la différence entre les deux plus grands.
* **Faites-le sans utiliser sort().** 

### Ajax
![C'est du propre](http://scrat.hellocoton.fr/img/classic/avis-ajax-5000-je-nettoie-tout-distribues-gratuitement-13137164.jpg)
* [D'habitude, sur une page web, le fonctionnement est asynchrone :](https://fr.wikipedia.org/wiki/Client-serveur) l'utilisateur clique, les infos sont envoyées par le navigateur puis traitées par le serveur web. Des infos sont renvoyées par le serveur web et affichées par le navigateur.
* Avec Ajax, des infos sont envoyées et traitées "en direct". 
* Un exemple? Sur un formulaire classique, vous remplissez les champs, cliquez sur le bouton et recevez des infos en retour (pour savoir si vous avez bien rempli le formulaire, par exemple). Avec Ajax, les infos sont envoyées au fur et à mesure que vous remplissez les champs, sans autre intervention de l'utilisateur. 
* Pour cela, il vous faudra donc du HTML (et du CSS pour que ce soit joli), du javascript (et l'objet [XMLHttpRequest](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)), maîtriser le DOM et connaître XML.

#### XML ?!
* XML reprend le même objectif que celui qu'on a vu pour JSON : stocker des données dans un fichier. Sauf qu'il utilise pour cela une syntaxe bien précise, avec notamment des balises (comme HTML). Ca donne quelque chose comme ça (en l'indentant, ce sera tout de suite plus lisible... comme HTML) : 

      `<?xml version="1.0"?>`
       `<contact-info>`
       `<name>Tanmay Patil</name>`
       `<company>TutorialsPoint</company>`
       `<phone>(011) 123-4567</phone>`
      `</contact-info>`

#### OK mais comment ça marche? 
* [JSON/AJAX/jQuery](http://www.alsacreations.com/article/lire/1161-json-ajax-jquery-jsonp-getjson.html)
* [La doc qui va bien](http://api.jquery.com/jquery.ajax/)

#### Des liens pour mieux comprendre
* [La page wikipedia](https://fr.wikipedia.org/wiki/Ajax_(informatique))
* [Soudain, tout devient plus clair](https://developer.mozilla.org/fr/docs/AJAX/Premiers_pas)
* [XML sur Openclassroom](https://openclassrooms.com/courses/structurez-vos-donnees-avec-xml/qu-est-ce-que-le-xml)
* [XML en détail](https://www.w3.org/XML/)
* [Une petite présentation d'Ajax](http://boulogne.simplon.co/wp-content/uploads/2016/02/Tutoriel-JQuery-Ajax-Introduction.pdf)

#### Exercices
##### Le formulaire client
Créer  un fichier JSON  contenant  des  informations  sur  un client (nom, prénom, âge, profession, email, téléphone etc...) 
Créer une liste déroulante avec les noms des clients de la base et  lorsque  que  vous  sélectionnez  un  client,  l'ensemble de ses  informations apparaissent plus bas avec AJAX. 

##### Trouve ma ville
* [Avant de commencer : ExpressJs](http://expressjs.com/fr/)
* [Avant de commencer : ExpressJS sur OC](https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js/le-framework-express-js)
* [Avant de commencer: tuto en ligne de commande](https://github.com/azat-co/expressworks)

###### Les consignes
Sur une page, prévoyez les fonctionnalités suivantes :   
**Step 1 : Météo**
Afficher la météo de Toulouse (température en °C et description). Utilisez une requête vers OpenWeather.

**Step 2 : Adresse**
Récupérer la latitude et la longitude de Saint-Gaudens. Utiliser une requête vers GoogleMaps Api (pas la peine de clé API si vous ne faites pas bcp de requêtes).

**Step 3 : Itinéraire**
Récupérer le temps et la distance d'un itinéraire de Toulouse à St Gaudens. Utiliser une requête vers GoogleMaps API.

**Bonus : Tout-en-un**    
L'utilisateur saisit une ville pour obtenir :    
* la mété
* l'heure
* la latitude et la longitude
* le temps et la distance depuis St Gaudens.

**Bonus ultime : affichez l'heure**

## Vendredi
### On reprend Ajax calmement

``` javascript
function traiteResultat(){
	console.log("resultat", this.responseText);
	var data = JSON.parse(this.responseText);
	console.log('Nom 0', data.participants[0].nom);
}

var requete = new XMLHttpRequest();
requete.onload = traiteResultat;

requete.open("get", "users.txt", true);
requete.send();


{
	"participants":[
		{
			"id":1,
			"nom":"Durant",
			"prenom":"Lea"
		},
		{
			"id":2,
			"nom":"Dupond",
			"prenom":"Joe"
		},
		{
			"id":3,
			"nom":"Martin",
			"prenom":"Jean"
		}
	]
}

```

:warning: Une étrangeté est à noter dans ce 1er exemple très basique : la référence à `this.responseText``
 dans la fonction `traiteResultat()`.

En fait, écrit de cette manière, traiteResultat s'éxecute dans le contexte ( aussi appelé **scope** )ππ de l'objet `requete` et non pas
 dans le contexte  "global" du script.

  En effet, si on essaye de logger `this` dans la fonction, on s'aperçoit que `this` renvoie en fait
  à l'objet XMLHttpRequest...

```javascript
function traiteResultat(){
	console.log("scope", this);
	// ...
}
```

C'est une des particularités du javascript 5 : le *scope* d'une fonction n'est pas forcèment celui dans lequel on
déclare la fonction.


Ici le scope dans lequel s'éxecute la fonction après réception des données, et celui de l'objet `requete`.

Oui et alors ? me direz vous...
Et bien le problème, est que, dans l'état, on ne pourra pas appeler les méthodes déclarées dans le contexte globale depuis la fonction `traiteResultat()`...

La solution ?

1. Il existe une "obscure" fonction **bind()** en javascript, qui permet de choisir le contexte dans lequel s'éxecutera une fonction.

2. on récuperera la valeur de responseText à partir de l'event, ou plutôt le target de l'event.


```javascript
/* la déclaration du paramètre event est facultative, mais son utilisation nous permet de récupérer
la référence de l'objet XMLHttpRequest, dans la mesure où c'est lui qui émet l'event,
et que par conséquent, c'est lui le target.
*/

function traiteResultat(event){
	console.log("resultat", event.target.responseText);
	var data = JSON.parse(event.target.responseText);
	console.log('Nom 0', data.participants[0].nom);
}

var requete = new XMLHttpRequest();

/* l'ajout de bind(this) permet de définir que l'on veut que
la fonction traiteResultat soit
 executée dans le contexte courant*/
requete.onload = traiteResultat.bind(this);

requete.open("get", "users.txt", true);
requete.send();
```

**Ancienne méthode IE9& -**

[ cf Ajax - OpenClassRoom ](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)

```javascript
function onLoadingState(event){
	console.log('data');
	if (requete.readyState === requete.DONE && requete.status === 200) {
		console.log('resultat', requete.responseText);
		var data = JSON.parse(requete.responseText);
		console.log('Nom 0', data.participants[0].nom);
	}
}

var requete = new XMLHttpRequest();
requete.addEventListener('readystatechange', onLoadingState );

requete.open("get", "users.txt", true);
requete.send();
```

### Les formulaires
On va trouver plein de types de champs : 
* range
* color
* hidden
* time
* datetime
* number
* search
* tel
* url

#### Quelques liens
* [Tuto](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/My_first_HTML_form)
* [Types de champs](https://www.tutorialspoint.com/html/html_forms.htm)
* [Validation de formulaire](https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Formulaires/Validation_donnees_formulaire)

### Exercice
#### Gestion d'utilisateurs
* Créez un formulaire d'inscription. Dans celui-ci l'utilisateur est invité à saisir : nom, prénom, login (ne doit pas déjà être utilisé), sexe (bouton radio), mot de passe (au moins huit caractères dont au moins une majuscule, un caractère spécial et un chiffre), date de naissance, ville, mail (valide), url de son site (valide), ses hobbys (max 200 caractères), son numéro de téléphone (XX.XX.XX.XX.XX) ainsi que sa couleur préférée. 
* Bonus : implémenter l'autocomplétion pour la ville. 
* Bonus 2: pas besoin de soumettre le formulaire pour contrôler les champs.  
* Stocker les données récupérées. Ce peut être l'occasion de jeter un oeil au localStorage introduit par HTML5.
* Créez un formulaire de connexion. L'utilisation saisit un login et un mdp. Si les deux correspondent, on l'autorise à se connecter et on l'accueille avec un message du type : "Bienvenue <prénom> <nom>".

### De la lecture
#### UI/UX

* [Apple Design guidelines](https://developer.apple.com/design/)

* [Google Material Design](https://www.google.com/design/spec/material-design/introduction.html)
	- [Google Design](https://design.google.com)

* [Microsoft : Design Universal Windows App](https://dev.windows.com/fr-fr/design)

* [:book: 52 weeks of UX ](http://52weeksofux.com/tagged/week_1)

##### Inspiration
+ [Dribbble](https://dribbble.com) : réseau social / portfolio pour designers
+ [Behance](https://www.behance.net) : réseau social / portfolio pour designers ( racheté par Adobe )

