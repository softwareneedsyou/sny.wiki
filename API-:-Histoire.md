#Histoires
Une histoire est constituée d'un ou plusieurs niveaux, lui-même constitué de 0, 1 ou plusieurs tests.
  * History
      * Level(s)
          * Test(s)

La structure d'un test est définit par le plug-in dont il st lié 

## histoire (plug-in)
> TODO

## histoire (fichier)
Une histoire sous forme de fichier (forme simple) est un simple fichier ZIP dont l'extension à été modifier.

Sa structure ressemble à ceci :
  * /
      * index.xml
      * description.txt _(facultatif)_
      * test/
          * _contenu dépendend du compilateur utilisé_

La strcture du fichier index.xml est défini par un schema (_TODO: lien).  
_Note: écriture = balise {attribut(s)}._
  * history {compiler}
      * title
      * description {type} (_optionnel_)
      * levels
          * level {name}  [1;[
              * description {type} (_optionnel_)
              * resume {type} (_optionnel_)
              * tests {file}
                  * test {id, name, resume}  [0;[

Valeurs possibles :
  * `<type>`
      * text
      * file

Le fichier doit respecter le schéma sinon la validation échouera et ne sera pas lu/traiter.
