Documentation technique pour utiliser notre application todo-list:
Notre application permet de faciliter l'enregistrementet la manipulation des taches pour les internautes.
Notre application a pour but de faciliter le travail et l'organisation de nos utilisateurs à travers des to-do-lists.
Pour commencer, on doit télécharger l'application et d'utiliser nodeJs pour installer Jasmine.
le lancement de l'application.
****** Initialisation *********
- Pour commencer il faut télécharger l'application ainsi que Node.
- lancer Node, lancer l'invite de commande de node pour pouvoir installer Jasmine. avec l'instruction "npm install"
- Ouvrir le fichier index.html dans votre navigateur

_***** Structure de fichiers *******_
- js
  * app.js   // fichier qui lance l'application
  * controller.js
  * helper.js
  * model.js
  * store.js
  * template.js // s'occupe du contenu à afficher
  * view.js  // s'occupe de l'affichage
-  node_modules
  * todomvc-app-css
  * index.css
  * todomvc-common
  * base.css
  * base.js
  * .DS_Store
- test
  * ControllerSpec.js
  * SpecRunner.html
-.DS_Store
-.gitignore
- index.html
- license.md
package.json
package-lock.json


***** Test ********

Pour pouvoir utiliser les tests unitaires, il est nécessaire de lancer le fichier "SpecRunner.html" se trouvant dans le dossier "test" du projet
******** Note ********
Le code JS utilise node.js
les tests sont écrits en utilisant Jasmine
