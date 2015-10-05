## Using login endpoint, with cookies

Clients can authenticate against Drupal via the `api/v1.0/login` endpoint ([see more](login)).

Example written in Angular: https://github.com/Gizra/angular-restful-auth

## Using token-auth module

The RESTful project comes with the optional **RESTful token authentication** module, which allows you to authenticate a REST call using a token.

The endpoint for this is `api/login-token` ([read more](token-auth)).