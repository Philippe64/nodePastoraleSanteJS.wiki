Welcome to the nodePastoraleSanteJS wiki!
=========================================

Vous trouverez ici la description technique de l'application

Nous allons la decrire en trois sections :

1.  NodeJS serveur

2.  PHP serveur

3.  Application Web PastoraleSante

Partie NodeJS serveur
---------------------

Le serveur a été bati suivant le modèle décrit par
[http://nodebeginner.org/](<nodeBeginner>) ou sa traduction en
Français[http://nodejs.developpez.com/tutoriels/javascript/node-js-livre-debutant/](<Node%20livre%20du%20débutant>)  
Il n'utilise pas le framework express. D'une façon générale, j'essaye autant que
faire ce peut, de coder en pure vanilla js.

L'architecture est la suivante :
--------------------------------

###     Un module point d'entré : *lib/index.js*:

qui initialise le traitement et appelle le module *server*.  
Ce module *index.js* crée deux global object  
1- logger

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/**
 * chargement module gestion console 
 * il est defini "global" pour être appelé dans tous les modules dependants 
 */ 
global.logger = require('./logger.js').logger; 
logger.log ("Début Application : " , __dirname ););
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

2- Application

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/** 
 * definition de l'objet global Application 
 * il stock entre autre les paramètres du config.json 
 * et des paramètres propres à l'application : 
 * voir module pastoraleSante/njs/initApplication.js
 */ 
global.Application = {};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

###      le module serveur : *lib/serveur.js*

qui démarre le serveur http et quand il reçoit une requête:**(onRequest)**
appelle le module *routeur .*

###     module routeur : *lib/routeur/js*

qui analyse l’url de la request et utilise un module

*handle* qui contient les différentes routes de traitement en fonction l’url

Les différents modules de traitement ont la charge de renvoyer au client la
réponse.

-   Le module *ico* qui traite la demande favicon.ico

-   Le module *handleRequest* qui est un des modules appelé par le routeur et
    qui traite toutes les autres demandes

###     module handleRequest : *lib/requestHandlers.js, fonction handleRequest*

Il traite les demande de pages de l'application **pastoraleSante**, dont le
chemin au répertoire les contenant, a été défini dans le fichier *config.json*
si heberge sous windows le chemin est le chemin absolu du repertoire par exemple
c:/pastoraleSante ou tout autre adresse ou
c:/nodePastoraleSanteJS/pastoraleSante Si hebergé sous linux, c'est le chemin à
partir de root, par exemple /home/user/pastoraleSante/ ou toute autre adresse ou
/home/user/nodePastoraleSanteJS/pastoraleSante/

-   La page demandée n'est pas spécifiée **./** On commence par vérifier à
    l'aide du module *sesh* , si un objet *user\_session* a déjà été créé
    pour ce client, dans le cas contraire, un objet *user\_session* est crée et
    son id est inclus dans la réponse au client dans un cookie session.
    le module retourne une réponse de redirection vers la page
    **./default.html** du répertoire pastoraleSante.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    /**
     *  gestionnaire de sessions
     * Attention les sessions sont detruites à l'arret du serveur
    */
    var sessionManager = require("sesh");

    .../...  get cookie session
	// set session cookie header
    var cookieToSendBack = [];
    var cookieSession = user_session.getSetCookieHeaderValue();
    cookieToSendBack.push(cookieSession);

	.../... send back response  redirect to default.html
	response.writeHead(302, {
	     'Set-Cookie' : cookieToSendBack 
	     ,'location' : '../default.html' 
	   }
	);
	response.end();
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ 


-   La page demandée a pour extension **.js** On vérifie alors si le répertoire
    parent de cette page est **njs** (ex : *./njs/geteditparoisse.js*), si
    oui , cela signifie que cette page est un script javascript à exécuter côté
    serveur . On vérifie la présence du cookie session , sinon redirection vers
    page **./** qui reinitilisera la session (cf ci-dessus).

-   on utilise le module *getDataFromReq* pour récupérer les valeurs des
    paramètres passés (*get* ou\* post*) lors de l’envoi d’un formulaire d’une
    requête ajax. Ces paramètres sont stockés dans l’objet *user\_session*

-   L’exécution est lancé avec en paramètres : l'objet *request*, l'objet
    *user\_session* et une fonction *callBack* qui renverra le réponse à retourner au client.  
    Les scripts serveur , s'interdisent de renvoyer directement une réponse au
    client, pour quelques motifs que ce soient. C'est toujours le module
    requestHandlers.js qui renvoie la séponse au client.

-   La page demandée a toute autre extension , y compris les pages **.js**
    hormis celles du répertoire **njs** :  
    La page est renoyée au client si elle existe, sinon réponse erreur 404.

### module ico :  *lib/requestHandlers.js, fonction ico*

le fichier *favicon.ico* de l'application pastoraleSante est envoyé au client.

Les scripts serveur :
---------------------

Actuellement seulement deux scripts  (répertoire pastoraleSante/njs) sont utilisés.

### initApplication.js

qui en fait un module, mais relatif à l’application.  
Il consiste à enrichir l’objet **global.Application** défini dans le module
*index.js,* Il est destiné à contenir des données propres à l’application dont
pourrait avoir besoin les autres modules.  
Il contient entre autre la propriété *dirAppl*i du fichier config.json, sour le
nom *dirApplication,* qui pourra donc être utilisé dans tous les modules comme
*Application.dirApplication*.

### getEditParoisse.js

C’est le script principal de l’application. il répond à toutes les demandes
*ajax* de l’application.  
Les paramètres de la demande sont récupérés de l’objet *user\_session.*  
En faction d’un des paramètres : *action* , différentes fonctions sont appelées,
qui retournent toutes via la fonction *calback* passée en paramètre un objet
*json* , avec trois propriétés : *status* (failed/succes) , et *answer,* que le
script client originaire de la demande traitera en:
 
    JSONresponse = JSON.parse(xhr.responseText);
    
Pour la génération des pdf il utilise le module **html-pdf**

     var pdf = require('html-pdf');
     // check https://github.com/marcbachmann/node-html-pdf for options description

### modules spécifiques

En plus des modules standards de NodeJS : **server, fs, path, url, util,
require..**, le serveur utilise des modules non standards: 

1. **tracer** : npm
install tracer , module remplacant la methode console et qui est utilisé par le
module *.lib/logger.js* voir : [https://github.com/baryon/tracer](<https://github.com/baryon/tracer>) 
2. **lowdb** : npm install lowdb , mini base json pour stocker les traces et qui est utilisé par le même module *lib/logger.js*, voir : [https://github.com/typicode/lowdb](<ttps://github.com/typicode/lowdb>) 
3. **sesh** : npm install sesh , gestionnaire léger de session, utilisé par le module *lib/requestHandlers.js* voir, : [https://github.com/marak/session.js](<https://github.com/marak/session.js>) 
4. **formidable** : npm install formidable ,permet de récupérer de l'objet request, les paramètres et/ou fichiers envoyés par "post" ce module est utilisé par le module *lib/getDataFromReq.js*, qui
recupére les data via get ou post, voir: [https://github.com/felixge/node-formidable](<https://github.com/felixge/node-formidable>)
5. **html-pdf**  : npm install -g html-pdf , genere un fichier pdf à partir de code en html, est utilisé par le module *pastoraleSante/njs/geteditparoisse.js* voir
[https://github.com/marcbachmann/node-html-pdf](<https://github.com/marcbachmann/node-html-pdf>)

Partie PHP serveur
------------------

Rien de particulier, il faut indiquer au serveur Apache ou IIS le **chemin du
repertoire pastoraleSante**.  
Le seul module qui se sert de PHP :
*pastoraleSante/php/geteditparoisse.php*  , passe l'instruction:

    ini\_set("error\_log", "./pastoraleSante\_errorfile.log"); 
pour indiquerl'adresse du fichier log.   
Comme pour le serveur nodeJS il exploite les données transmises  par post ou get des appels ajax.    
Ce module est le strict portage en php du module *njs/geteditparoisse.js*    
Pour la génération du pdf il utilise la classe  **mpdf60** 

     require_once('../mpdf60/mpdf.php');
     // see http://mpdf1.com/manual/index.php?tid=184 for explanation of parameters   

Partie Application Web Pastorale Sante
--------------------------------------
