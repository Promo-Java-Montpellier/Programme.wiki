

# Savoir gérer les évolutions front efficacement.
## Pensez à compléter votre Wiki avec vos nouveaux acquis. Valable pour tout. (front et back)

### Reprendre le site couturière : implémenter les pages web avec le moteur de template Vuejs

### Choisissez vos sujets de présentation (quels duos présentent quoi et quand ? sachant qu'il en faut une tous les jours)

## Objectifs : 
* Apprendre à faciliter les évolutions du site
* Rechercher l'efficacité : obtention rapide d'un résultat
* Apprendre à maitriser son environnement de travail (pas de replit mais avec votre IDE)
* Premiers pas vers un framework JS

## Compétences visées :
* Aborder un framework JS pour créer les templates
* Apprendre à ne pas dupliquer le code commun à chaque page (exemple Navbar, footer et aussi les blocs que vous avez créés où il n'y a juste que le contenu qui change d'une page à l'autre. etc)
* Apprendre un préprocesseur CSS
* Utiliser les outils de travail Agile (Stand up, Trello, post it, pair programming, PPP (Produit, Prévu, Problèmes)

### Tous les soirs 1/4 d'heure avant la fin de la journée, écrire le PPP au client

## Prérequis

- Un server Web pour servir les pages html en local sur votre ordi
    - [nodejs](https://nodejs.org/en/) 
    - [expressjs](http://expressjs.com)
    - [local-web-server](https://www.npmjs.com/package/local-web-server)
- package manager
    - [npm](https://www.npmjs.com) et/ou [yarn](https://yarnpkg.com/lang/en/)
- [vuejs](https://vuejs.org)

### Lundi
* Stand up
* Présentation
* Réunion de travail avec le client  : Passage en revue des projets, fixation des prochains objectifs (timebox de 20' : le client est pressé, exigeant, il paie pour avoir ce qu'il veut.)
* Débrief suite à la réunion client : organisation des équipes pour atteindre les objectifs fixés par le client.
    * Installation des prérequis,
    * installer un server web local 
    * du framework VueJs,
    * configuration de l'IDE
    * ...

### On reprend le JS

Petit rappel ;) > Attention à l'emplacement de vos scripts dans votre HTML, cela a une influence sur le fonctionnement même de la page !
[Comment ça marche](https://blog.logrocket.com/how-browser-rendering-works-behind-the-scenes-6782b0e8fb10)

* [Commencer par comprendre "this"](http://javascriptissexy.com/understand-javascripts-this-with-clarity-and-master-it)
* [Rappel sur les objets](http://javascriptissexy.com/javascript-objects-in-detail/)
* [C'est quoi déjà, un prototype?](http://javascriptissexy.com/javascript-prototype-in-plain-detailed-language/)
* [Retour sur le scope](http://javascriptissexy.com/javascript-variable-scope-and-hoisting-explained/)
* [Ce qu'il faut savoir sur les fonctions dans des fonctions](http://javascriptissexy.com/understand-javascript-closures-with-ease/)
* [Bref, lisez tout ce qu'il y a sur Javascript.isSexy](http://javascriptissexy.com/)


## Exercice : créer une Todo list avec VueJs
Vos étapes
* Faire marcher une page HTML avec VueJs.
* Afficher une liste
* Supprimer ou ajouter dynamiquement un élément à la liste 

**!! A rendre pour dimanche. !!**

### Mardi 

* Stand up
* Présentation
* Kata
* Projet

#### Kata (en js)
Créez une fonction qui renvoie, à partir d'une chaîne de caractères, le nombre de voyelles (a,e,i,o,u,y) que celle-ci contient

#### Projet
Transformer vos pages HTML en templates avec VueJs

[Introduction](https://fr.vuejs.org/v2/guide/index.html)

[Les composants](https://fr.vuejs.org/v2/guide/components-registration.html)

### Mercredi
* Stand up
* Présentation
* Correction exos Java avec Agnès
* Projet : les préprocesseurs Css : Saas

#### Matin

* Correction des exos de la semaine dernière avec Agnès (Java)

#### Après midi : 

Transformez vos CSS avec SASS et soyez prêts à pouvoir modifier rapidement en live tout ce que vous demandera le client lors du prochain rendez-vous.


#### Sass et Compass (un peu de lecture)
### Bref retour sur HTML/CSS
* [Couleurs en CSS](http://www.quackit.com/css/css_color_codes.cfm)
* [HTML/CSS avancé](http://learn.shayhowe.com/advanced-html-css/)

### C'est quoi un reset CSS?  
En 2 mots : chaque navigateur gère l'affichage à sa façon. Le reset CSS permet d'assurer l'uniformisation du rendu de votre page sur tous les navigateurs. 
* [Un article sur le sujet](https://www.alsacreations.com/astuce/lire/36-reset-css.html)


### Les préprocesseurs CSS : SASS  
En deux mots : se faciliter la vie pour rédiger des CSS, avec une meilleure lisibilité. 
* [Le site de SASS](http://sass-lang.com/)
* [Tuto codecademy](https://www.codecademy.com/learn/learn-sass)

Vous produisez alors des fichiers SCSS qu'il ne vous reste plus qu'à convertir en fichiers CSS.
```sass input.scss output.css```

Pour ne pas le faire à chaque fois, laissez SASS le faire automatiquement :  
```sass --watch input.scss:output.css```

Et, quitte à faire, laissez-le carrément surveiller le dossier où vous écrivez vos fichiers SCSS :   
```sass --watch app/sass:public/stylesheets```


#### Si vous souhaitez  aller plus loin Compass   
Et le mieux, dans tout ça, c'est qu'il existe un framework pour faire le boulot (et surtout les mixins) à notre place. En plus, Compass dispose de son propre reset.   
* [Compass : un framework SASS](http://compass-style.org/)
* [Compass inclut notamment Blueprint](http://blueprintcss.org/)
* [SASS et Compass, comment ça marche?](https://code.tutsplus.com/tutorials/using-compass-and-sass-for-css-in-your-next-project--net-6520)

Et des frameworks comme ça, il y en a plusieurs : 
* [A voir aussi : Bourbon](http://bourbon.io/)

#### PostCSS  
[PostCSS](http://davidtheclark.com/its-time-for-everyone-to-learn-about-postcss/) est un bon candidat pour remplacer SASS à terme. Pratique et modulable, il a tout pour plaire. 


### Jeudi

* Stand up
* Présentation
* Randori
* Projet : Continuez sur SASS et VueJs

#### Randori (en js)
Prendre un caractère tous les deux caractères, pour créer une nouvelle chaîne de caractères à concaténer à ce qui reste de la première. 

Exemples de cryptage :
```  
"This is a test!", 1 -> "hsi  etTi sats!"
"This is a test!", 2 -> "hsi  etTi sats!" -> "s eT ashi tist!"
```  

Ecrivez deux fonctions : 
```  
function crypter(text, n)
function decrypter(encryptedText, n)
```  

#### Vendredi

* stand up
* Présentation
* Insertion emploi
* Projet : Rdv Client 

#### 14 heures rendez-vous avec le client.
Vous devrez être capable de démontrer que vous pouvez facilement et rapidement modifier le template d'une page, suivant les attentes du client qui auront sûrement changées ;)

