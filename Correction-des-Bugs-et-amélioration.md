**Etape 1 :**
*** Bug 1 : Trouvé sur le fichier controller.js (ligne 96) faute de frappe sur le nom de la fonction addItem (est écrite adddItem)
Controller.prototype.adddItem = function (title)
*** Bug 2 :  Trouvé sur le fichier "store.js", Conflit d'identifiant, on a génération de deux identifiants pour le meme élément : id, newId.
 pour résoudre ce confilit on peut utiliser une fonction Date.now qui renvoit le nombre de milles secondes écoulés depuis le 1er Janvier 1970 00:00:00 UTC.
on supprime le newId et on laisse un seul identifiant id.

***** Amélioration :**
L'amélioration peut etre faite dans le fichier "controller.js" :
il y a aucun besoin d'utiliser la boucle ForEach, on peut directement tester si Item.id=id.(ligne 165).
sur la ligne 169, la console.log permet d'afficher l'id de l'élément qui vient d'etre supprimé or qu'il y a aucune 
instruction qui permet d'indiquer que la suppression est faite, dans ce cas on peut dire que la console.log permet ici
d'afficher de mauvaises informations car elle va pas afficher une information qui est déjà supprimer pour celà il convient de la mettre apres le render :


self.model.remove(id, function () {

self.view.render('removeItem', id);
		
});
*******************************************************************************************************************************************************

**Etape 2:**
Les Tests : voir dossier "test"
Pour faire les tests, j'ai utilisé la commande "npm install" pour installer tous les fichiers Jasmine.
Tests et commentaires dans ControllerSpec.js

