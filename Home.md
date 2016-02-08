Welcome to the nodePastoraleSanteJS wiki!
=========================================

Vous trouverez ici la description technique de l'application

Partie NodeJS serveur
---------------------

Le serveur a été bati suivant le modèle décrit par
[http://nodebeginner.org/](<nodeBeginner>) ou sa traduction en
Français[http://nodejs.developpez.com/tutoriels/javascript/node-js-livre-debutant/](<Node%20livre%20du%20débutant>)  
Il n'utilise pas le framework express. D'une façon générale, j'essaye autant que
faire ce peut, de coder en pure vanilla js.

L'architecture est la suivante :
--------------------------------

Un module point d'entré : *index.js*, qui initialise le traitement et appelle le
module *server*

Le module *serveur* qui démarre le serveur http et quand il reçoit une requête
(onRequest) appelle le module *routeur .*  
  
Le module *routeur* qui analyse l’url de la request et utilise un module
*handle* qui contient les différentes routes de traitement en fonction l’url  
  
Les différents modules de traitement ont la charge de renvoyer au client la
réponse.

-   Le module *ico* qui traite la demande favicon.ico

-   Le module *handleRequest* qui est un des modules appelé par le routeur et
    qui traite toutes les autres demandes

### module handleRequest :

Il traite les demande de pages de l'application **pastoraleSante**, dont le
chemin au répertoire les contenant, a été défini dans le fichier *config.json*

-   La page demandée n'est pas spécifiée **./** On commence par vérifier à
    l'aide du module *session* , si un objet *user\_session* a déjà été créé
    pour ce client, dans le cas contraire, un objet *user\_session* est crée et
    son id est inclus à la réponse dans un cookie session.  
    le module retourne une réponse de redirection vers la page
    **./default.html** du répertoire pastoraleSante.

-   La page demandée a pour extension **.js** On vérifie alors si le répertoire
    parent de cette page est** njs** (ex : *./njs/geteditparoisse.js*), si oui ,
    cela signifie que cette page est un script javascript à exécuter côté
    serveur . On vérifie la présence du cookie session , sinon redirection vers
    page **./** qui reinitilisera la session (cf ci-dessus).

-   on utilise le module *getDataFromReq *pour récupérer les valeurs des
    paramètres passés (*get* ou* post*) lors de l’envoi d’un formulaire d’une
    requête ajax. Ces paramètres sont stockés dans l’objet *user\_session.*

-   L’exécution est lancé avec en paramètres : l'objet *request*, l'objet
    *user\_session* et une fonction *callBack* qui renverra le réponse.  
    Ces scripts serveur , s'interdisent de renvoyer directement une réponse au
    client, pour quelques motifs que ce soient.

-   La page demandée a toute autre extension , y compris les pages **.js**
    hormis celles du répertoire** njs** :  
    La page est renoyée au client si elle existe, sinon réponse erreur 404.

### module ico

le fichier *favicon.ico* de l'application pastoraleSante est envoyé au client.

Les scripts serveur :
---------------------

Actuellement seulement deux scripts sont utilisés.

### initApplication.js

  
qui en fait un module, mais relatif à l’application.  
Il consiste à enrichir l’objet **global.Application** défini dans le module
*index.js, *Il est destiné à contenir des données propres à l’application dont
pourrait avoir besoin les autres modules.  
Il contient entre autre la propriété *dirAppl*i du fichier config.json, sour le
nom *dirApplication, *qui pourra donc être utilisé dans tous les modules comme
*Application.dirApplication*.

### getEditParoisse.js

C’est le script principal de l’application. il répond à toutes les demandes*
ajax  *de l’application.  
Les paramètres de la demande sont récupérés de l’objet *user\_session.*  
En faction d’un  des paramètres : *action *, différentes fonctions sont
appelées, qui retournent toutes via la fonction *calback* passée en paramètre un
objet *json* , avec trois propriétés : *status* (failed/succes) , et *answer,
*que le script client originaire de la demande traitera en *JSONresponse =
JSON.parse(xhr.responseText)*.  


 

 
