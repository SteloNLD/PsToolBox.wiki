Welcome to the PsToolBox wiki!


# $Context and $Response
These variables are globally available, every controller you write can acces and manipulate these variables,

##$Context
Contains the HTTP Listener Context Object.

##$Response
Contains the HTTP Listener Reponse Object.

## Authentication

if user need to be authenticated you could use the folow code sample
#Users should be authenticated.

    if (!$context.User.Identity.IsAuthenticated) {       
        $response.StatusCode = 403
        Return
    }


Controller Execution is dertmined by the first folder part of the URL
http://localhost/ means /
http://localhost/home/ or http://localhost/home/about/ means home/

## Default redirection.
urls ending withoud / will be redirect with to a url with /
http://localhost/home will be redirected to http://localhost/home/
http://localhost/home/about will be redirected to http://localhost/home/about/