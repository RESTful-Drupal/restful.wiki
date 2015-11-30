Welcome to the RESTful wiki!

## Learning RESTful

* [Tutorials & blog posts (1.x)](Tutorials & blog posts (1.x))

* [Tutorials & blog posts (2.x)](Tutorials & blog posts)

## How to upgrade to RESTful 2.x
You can read on how to upgrade to RESTful 2.x [here](https://github.com/RESTful-Drupal/restful/wiki/Upgrading-from-1.x-to-2.x).

## Endpoints provided out-of-the-box
The RESTful module and the RESTful example modules provide the following endpoints. Some of these can be enabled or disabled in your Drupal site's config at `admin/config/services/restful`

URL | Description
:------------- | :-------------
[api](api-discovery) | API discovery
[api/v1.0/role-name](content-per-role) | Content per role
[api/v1.0/users](user-entity) | export the "User" entity
[api/v1.0/login](login) | login a user and return a JSON along with the authentication cookie
[api/file-upload](file-upload) | file upload wrapped with RESTful
[api/session/token](session-token) | Export the CSRF token unique for each user
[api/v1.0/variables](variables) | Expose site variables to the REST API
[api/v1.0/tags](tags) | Export taxonomy terms
[api/v1.0/watchdog](watchdog) | Expose watchdog entries to the REST API
[api/v1.0/node_user](node_user) | Expose the content along with the author name
[api/login-token](token-auth) | Authenticate a REST call using a token
[api/refresh-token](refresh-token-auth) | Refresh the authentication token

## Creating custom endpoints

* [defining your own RESTful plugin (1.x)](1.-Defining-your-own-RESTful-plugin-(1.x))
* [defining the public fields (1.x)](2.-Defining-the-public-fields-(1.x))
* [defining the endpoint's available routes (URLs)](Defining-the-endpoint's-available-routes-(URLs))

## Common scenarios & recipes

#### Users
* [Authenticating](3.-Authentication) to Drupal via REST
* requesting the [current user](Obtaining-the-current-user) information ([also 1.x version](Obtaining-the-current-user-%5BRESTful-v1%5D))
* [registering a new user](https://github.com/RESTful-Drupal/restful/issues/450#issuecomment-95833318)

#### Entities
* [saving an entity](Saving-an-entity-back-to-Drupal) back to Drupal
* using Drupal core's block visibility to [return entities visible at a specified path](Using-block-visibility)
* [Filter on taxonomy term name, instead of term ID](Filter-on-term-name)
* [custom field access control](Custom-field-access-control)

#### Client-side Frameworks
* [usage with Backbone.js](Usage-with-Backbone.js)
* [usage with EmberJS](http://anthonygore.com/running-headless-drupal-7-javascript-application-framework/) (3-part series)

## Edge cases

* working with "old-school" modules that directly add data to an entity (e.g. in node_load)? Read what do to [when a property isn't available](When a property isn't available).
* [Using a different field for URL ID](Using-a-different-field-for-URL-ID)
* Creating a resource that [takes data from a secondary database](Creating-a-resource-that-takes-data-from-a-secondary-database)

## Frequently asked questions

See the [FAQ](faq) section.