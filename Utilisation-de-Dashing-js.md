# Dashing-js

## About

[dashing-js](https://github.com/kakaruto/dashing-js) est une ré-implémentation de [dashing](http://shopify.github.io/dashing/) en [node.js](http://nodejs.org/) qui a l'avantage d'être en js :trollface: et d'avoir un patch pour fonctionner avec IE.

## Exemples de dashboard

- [Dashboard Santé - BL.Patient](http://dashboard-pfs:3030/socrate)
- [Dashboard e.Sedit PLA/Gammes autonomes - général](http://dashboard-mtp/prod-mtp)
- [Dashboard e.Sedit PLA/Gammes autonomes - CESA](http://dashboard-mtp/cesa)
- [Dashboard e.Sedit PLA/Gammes autonomes - CESA C/S](http://dashboard-mtp/cesa-cs)
- [Dashboard e.Sedit PLA/Gammes autonomes - Équipe GF](http://dashboard-mtp/gf)
- [Dashboard e.Sedit PLA/Gammes autonomes - Équipe GRH](http://dashboard-mtp/grh)
- [Dashboard DTI - Socle](http://dashboard-socle:3030/socle)

## Installation

- Installer nodejs : http://nodejs.org/ et gros bouton install
- Git, pour windows : http://git-scm.com/download/win (pensez à sélectionner l'ajout de git dans le path de windows)
- Ouvrir une invite de commande 
- Installation du package dashing-js : `npm install -g git+https://github.com/berger-levrault/dashing-js.git`
- Aller dans un répertoire qui va contenir le dashboard : `dashing-js new nom_du_projet_du_dashboard`
- Aller dans le répertoire créer par la ligne de commande : `cd nom_du_projet_du_dashboard`
- Installation des dépendances : `npm install`
- Lancement du serveur : `dashing-js start`
- Naviguez vers `http://localhost:3030`

## Widgets

### Liste des widgets existants

:information_source: Les widgets de dashing ruby sont compatibles avec dashingjs https://github.com/Shopify/dashing/wiki/Additional-Widgets, il faut juste réécrire les jobs en Javascript

- [Widget Jenkins Build](https://gist.github.com/kakaruto/7731fe5e55df41717f27)
- [ReverseHotness](https://gist.github.com/kakaruto/9f98ef7b7d7d226458b5)
- [Widget Mantis](https://gist.github.com/kakaruto/af2814c3b28f45593d72)
- [Job Warnings](https://gist.github.com/kakaruto/d0f3e71359ca93498743)
- [Job Tasks](https://gist.github.com/kakaruto/04d2a742820eeb1226dd)
- [Job FxCop](https://gist.github.com/kakaruto/4863a7d5640a90155685)
- [Job CodeCoverage](https://gist.github.com/kakaruto/5a56ab06b854b4020501)
- [Widget Hotness Meter](https://gist.github.com/andre-morassut/8670610)
- [Widget Hotness List](https://gist.github.com/andre-morassut/8705385)
- [Widget Hotness Number](https://gist.github.com/andre-morassut/8730056)
- [Widget Text status](https://gist.github.com/andre-morassut/9345208)

### Installation d'un widget

- Il faut récupérer le gist_id dans l'url, exemple : https://gist.github.com/kakaruto/d0f3e71359ca93498743 , le gist_id est d0f3e71359ca93498743
- Dans le répertoire du dashboard faire un : dashing-js install gist_id
- Modifier les fichiers rajoutés pour qu'ils fonctionnent avec votre environnement
- :warning: Certains jobs ont des dépendances externes, il faut modifier le package.json en conséquence et faire un npm install (la dépendance est notée dans la description du widget/job)

## Problèmes connus

- Dashing utilise les Server Sent Events pour transmettre les informations, malheureusement Sophos bloque par défaut ce protocole (enfin il le bloque jusqu'a que la connexion se ferme, ce qui n'arrive pas avec dashing [source]( http://stackoverflow.com/questions/12978466/javascript-eventsource-sse-not-firing-in-browser) ). Il faut donc désactiver le contrôle des téléchargements, ou se rapprocher des admins pour qu'ils "trust" le serveur.