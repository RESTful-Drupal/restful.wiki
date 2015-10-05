## Using login endpoint, with cookies

You will need to have Drupal give you an authentication cookie either by manually logging in to your Drupal site, or via the `api/v1.0/login` endpoint ([see more](login)).

Once your client has the auth cookie, it can send that back with every request and Drupal will know the REST request has come from an authenticated user.

## Using token-auth module

The RESTful project comes with the optional **RESTful token authentication** module, which allows you to authenticate a REST call using a token.

The endpoint for this is `api/login-token` ([read more](token-auth)).

Example written in Angular: https://github.com/Gizra/angular-restful-auth
