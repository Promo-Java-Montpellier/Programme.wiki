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


## Jeudi
### Randori : Presque Minuit!
* Ecrivez une fonction minutesTillMidnight(heure), où _heure_ est sous la forme "HH:MM".
* Cette fonction renvoie le nombre de minutes qui séparent _heure_ de minuit.

## Vendredi
### Ergonomie & accessibilité

* [8 universal web design principles](http://conversionxl.com/8-universal-web-design-principles-you-should-to-know/)
* [Loi de Fitts](http://glossaire.infowebmaster.fr/loi-de-fitts/)

[:memo: Design principles](http://www.sylvantech.com/~talin/projects/ui_design.html)

[:newspaper: In defense of eye candy](http://alistapart.com/article/indefenseofeyecandy)

##### Trends
- 1995 - 2010 : [évolution du Web Design](https://creativemarket.com/blog/2013/05/13/evolution-of-web-design)
- [20 ans de webdesign](http://blog.hubspot.com/marketing/look-back-20-years-website-design)
- [2004-2015](http://www.templatemonster.com/infographics/web-design-trends-years-2004-2014.php)
- [2010](http://www.smashingmagazine.com/2010/05/web-design-trends-2010/)
- 2017 : [Prédiction](http://www.creativebloq.com/features/10-top-ui-trends-for-2017)

##### UI Design Guidelines

- [Apple Design guidelines](https://developer.apple.com/design/)

- [Google Material Design](https://www.google.com/design/spec/material-design/introduction.html)
	- [Google Design](https://design.google.com)

- [Microsoft : Design Universal Windows App](https://dev.windows.com/fr-fr/design)
- [Saleforce Lightning Design System](https://www.lightningdesignsystem.com) : [:newspaper: Présentation](https://medium.com/salesforce-ux/salesforce-lightning-design-system-lightning-experience-everywhere-dd15400da69#.i860zxfmh)

##### Inspiration
+ [Dribbble](https://dribbble.com) : réseau social / portfolio pour designers
+ [Behance](https://www.behance.net) : réseau social / portfolio pour designers ( racheté par Adobe )

### UI, Ergonomie, UX

[:book: 52 weeks of UX ](http://52weeksofux.com/tagged/week_1)

### Un premier tour chez OpQuast (avant la certification)

[Accessibilité checklist 1](https://checklists.opquast.com/fr/accessibility-first-step/)

[Accessibilité checklist 2](https://checklists.opquast.com/fr/accessibility-second-step/)

### Et quelques liens en bonus

* [S'améliorer avec Js](http://developer.telerik.com/featured/leveling-up-your-javascript/)
* [Un peu de veille](http://www.scoop.it/u/thao-phan-dinh)
* [Ce qu'il vous faut pour gérer les dates](https://momentjs.com)