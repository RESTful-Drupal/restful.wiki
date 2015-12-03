Welcome to the RESTful wiki!

## Learning RESTful

* [Tutorials & blog posts (1.x)](Tutorials & blog posts (1.x))
* [Tutorials & blog posts (2.x)](Tutorials & blog posts)

## How to upgrade to RESTful 2.x
You can read on how to upgrade to RESTful 2.x [here](https://github.com/RESTful-Drupal/restful/wiki/Upgrading-from-1.x-to-2.x).

## Endpoints provided out-of-the-box
RESTful provides a number of endpoints out-of-the-box, and more are available in the supplied sub-modules.

* [List of default endpoints (1.x)](Endpoints provided out-of-the-box (1.x)).

## Creating custom endpoints

Version 2.x:
* [defining your own RESTful resource plugin (2.x)](1.-Defining-your-own-RESTful-plugin)
* [defining the public fields (2.x)](2.-Defining-the-public-fields)

Version 1.x:
* [defining your own RESTful plugin (1.x)](1.-Defining-your-own-RESTful-plugin-(1.x))
* [defining the public fields (1.x)](2.-Defining-the-public-fields-(1.x))

Going deeper:
* [defining the endpoint's available routes (URLs)](Defining-the-endpoint's-available-routes-(URLs))

## Data providers

RESTful 2.x comes with numerous "data provider" classes. The data provider class abstracts the data access functionality from the resource class.

* [List of data providers](list of data providers) available "out of the box".
* [assigning a different data provider](Assigning a different data provider) for your resource
* [creating a custom data provider](Creating a custom data provider)
* an example custom data provider: [access data from a secondary database](access data from a secondary database)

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