# Le principe

Un widget dashing va être composé par : 
* une partie graphique 
* un script permettant de mettre à jour la partie graphique en fonction des données reçues par les "jobs"

Un widget en soi n'est pas forcément spécifique à une source de données car ce sont les jobs (*.job.js sous le répertoire "jobs") qui s'occupent de transmettre les "events" qui sont distribués par dashing aux widgets.

# Les éléments à développer

## Partie graphique

Elle est composée de deux fichiers : 

* _Un fragment HTML_ : Dans ce fichier, vous décrivez la partie HTML de votre widget. Ce n'est **pas** une page HTML complète (pas de tag `head`, pas de tag `body`, etc.) mais simplement le sous-ensemble qui représente la structure de votre widget : cela peut être simplement une `div`!
* _Un fragment SCSS_ : Dans ce fichier, vous décrivez la partie [SCSS](https://en.wikipedia.org/wiki/Sass_(stylesheet_language)) de votre widget. C'est donc la partie "style" qui sera appliquée sur votre composant. C'est dans ce fichier que vous pouvez prévoir toute une collection de styles qui peuvent être activés ou désactivés selon les événements de données qui sont transmis à votre composant.

## Partie script

* Ce script en [coffeescript](https://en.wikipedia.org/wiki/CoffeeScript) a pour charge d'étendre la classe composant de Dashing : `class Dashing.MonWidget extends Dashing.Widget`
* Vous définissez ensuite l'interaction entre vos fragments graphiques et les données par l'événement "ondata" dans lequel vous poserez votre code : `onData: (data) ->`

_Note : d'autres événements, comme _`ready` _par exemple, sont disponibles. Inspirez vous des widgets existants._

# Quelques exemples :

* Voir la liste des widgets dans la page wiki [Utilisation de dashing](https://github.com/berger-levrault/dashing-js/wiki/Utilisation-de-Dashing-js)
* Voir la liste (pour inspiration) des [widgets tierce partie développés sur la version ruby](https://github.com/Shopify/dashing/wiki/Additional-Widgets)
