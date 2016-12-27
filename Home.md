Welcome to the PsToolBox wiki!


# $Context and $Response
These variables are globally available, every controller you write can acces and manipulate these variables,

##$Context
Contains the HTTP Listener Context Object.

##$Response
Contains the HTTP Listener Reponse Object.

## Authentication

if user need to be authenticated you could use the following code sample

    if (!$context.User.Identity.IsAuthenticated) {       
        $response.StatusCode = 403
        Return
    }

## URL mapping
URL Controller Execution is dertmined by the first folder part of the URL
http://localhost/home/ or http://localhost/home/about/ means Home/ 
In this case the HomeController wil be executed, the about/ part could be an action in the HomeController.

## Default redirection.
### URLs will always end with /
Urls ending withoud / will be redirect with to a url with /
http://localhost/home will be redirected to http://localhost/home/
http://localhost/home/about will be redirected to http://localhost/home/about/
### Content/ 
URls starting with Content/ wil be handled as normal file request toward the /Content folder.
It is recommended to keep your static files such as CSS, JS, PNG, GIF and FAVICON in this folder.
