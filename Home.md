Welcome to the PsToolBox wiki!


# $Context and $Response
These variables are globally available, every controller you write can acces and manipulate these variables,

##$Context
Contains the HTTP Listener Context Object.

##$Response
Contains the HTTP Listener Reponse Object.

These 2 vars could be used like this:

    if (!$context.User.Identity.IsAuthenticated)
    {
        $response.StatusCode = 403 #
        $buffer = [System.Text.Encoding]::UTF8.GetBytes("You need to be authorized to acces this page.")
        $response.ContentLength64 = $buffer.Length
        $response.OutputStream.Write($buffer, 0, $buffer.Length)
    }
    else 
    {
        $ViewData.UserIdentity = $context.User.Identity
        $ViewData.UserName = $ViewData.UserIdentity 
        'More of your code here'
    }

Controller Execution is dertmined by the first folder part of the URL
http://localhost/ means /
http://localhost/home/ or http://localhost/home/about/ means home/

## Default redirection.
urls ending withoud / will be redirect with to a url with /
http://localhost/home will be redirected to http://localhost/home/
http://localhost/home/about will be redirected to http://localhost/home/about/