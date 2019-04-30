# Semaine Node.js
## Objectifs
* Comprendre ce que c'est et l'utiliser
* Découvrir des modules indispensables
* Commencer à découvrir le back avec JS

## Lundi
### Correction des exos

### Découverte en autonomie
[Pourquoi utiliser Node.js?](https://medium.com/the-node-js-collection/why-the-hell-would-you-use-node-js-4b053b94ab8e)   

#### Vidéo de présentation
* https://www.youtube.com/playlist?list=PLVHlCYNvnqYqjnypg2Czw4vVjTL2gB7_e
* https://www.edx.org/course/introduction-node-js-microsoft-dev283x     

#### Tutos 
* https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js
* https://github.com/workshopper/learnyounode   
* https://codeburst.io/node-js-by-example-part-1-668376cd4f96
* https://codeburst.io/understanding-and-debugging-in-nodejs-fe6d7ab2f362
* https://codeburst.io/25-node-js-tutorials-1db3b1da0260
* https://glitch.com/edit/#!/node-beginner?path=README.md:1:0
* https://blog.risingstack.com/node-hero-tutorial-getting-started-with-node-js/
* https://github.com/azat-co/practicalnode
* http://nicholasjohnson.com/node/course/exercises/

##### Et encore un peu d'Express
* [ExpressJs](http://expressjs.com/fr/)
* [ExpressJS sur OC](https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js/le-framework-express-js)
* [Tuto en ligne de commande](https://github.com/azat-co/expressworks)

#### Théorie 
* https://codeburst.io/all-about-node-js-you-wanted-to-know-25f3374e0be7
* https://writingjavascript.org/development-environments/
* https://blog.risingstack.com/history-of-node-js/
* https://medium.freecodecamp.org/before-you-bury-yourself-in-packages-learn-the-node-js-runtime-itself-f9031fbd8b69

### Exercices
#### Nombre mystère, le retour
Refaites l'exercice du Nombre Mystère en utilisant Express et sans utiliser Math.random.  
L'utilisateur dispose d'un champ de saisie pour proposer un nombre. 

#### Chat
[Le repo github avec les consignes](https://github.com/ldevernay/node_chat)
    

## Mardi 
### Kata : Mastermind    
Ecrivez une fonction (mastermind).   
L'utilisateur va devoir deviner une chaîne de trois lettres générée aléatoirement. Chacune de ces lettres est A, B, C, D ou E.   
L'utilisateur a droit à trois tentatives.   
* ok (l'utilisateur a bien deviné).
* ko avec le détail pour chaque lettres (Non si la lettre n'est pas dans la chaîne à trouver, presque si elle y est mais pas à l'emplacement indiqué, oui si la lettre indiquée est la bonne).

#### Exemple 
L'utilisateur doit deviner la chaîne ABD.
* Premier essai : EAD renvoie [Non, presque, oui]
* Deuxième essai : ACD renvoie [oui, non, oui]
* Troisième essai : AAD renvoie [oui, presque, oui] et "perdu" (trois tentatives effectuées). Si l'utilisateur avait saisi ABD, il aurait eu comme message "gagné!".

### Exercices
* [Super Paint!](https://github.com/ldevernay/super_paint)    
Cet exercice va vous occuper pour la majeure partie de la semaine. 

## Jeudi & Vendredi : suite des exos
### Quelques petits projets Node
* [Blog](https://github.com/ldevernay/node_blog)
* [Tests unitaires](https://github.com/ldevernay/node_unittest)
* [Une Todo-list en API](https://github.com/ldevernay/node_todoAPI)
* [Un premier serveur avec Express](https://github.com/ldevernay/node_webserver)
* [Bosser avec des API](https://github.com/ldevernay/weather-node)
* [Une appli en ligne de commande](https://github.com/ldevernay/notes-node)

### Quelques liens utiles
* [Hébergement](https://www.openode.io/)
* [Doc offline de Node](https://thomashunter.name/nodejs-documentation-pdf)
* [Un livre de référence gratos et en français! :book:](https://oncletom.io/node.js/)

### Les modules NPM qui vous seront utiles
Cherchez-les sur [NPM](https://www.npmjs.com/) pour comprendre ce qu'elles font. 
* Express
* socket.io
* body-parser
* lodash :wrench: 
* axios 
* passport :key: 
* fs :file_folder: 
* momentjs (et son alternative ultra-légère dayjs) :calendar: 
* yargs : pour utiliser la ligne de commande

[.](https://www.youtube.com/watch?v=bjULmG8fqc8)

