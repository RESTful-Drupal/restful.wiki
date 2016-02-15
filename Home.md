Welcome to the RESTful wiki!

RESTful v2.x is the current recommended version. The 1.x documentation has been retained for those still using that version, and to help those upgrading to 2.x to see what has changed.

## Learning RESTful

* [Tutorials & blog posts (2.x)](Tutorials & blog posts)
* [Tutorials & blog posts (1.x)](Tutorials & blog posts (1.x))

## How to upgrade to RESTful 2.x
You can read on how to upgrade to RESTful 2.x [here](https://github.com/RESTful-Drupal/restful/wiki/Upgrading-from-1.x-to-2.x).

## The RESTful api: overview

* [Consuming your API](https://github.com/RESTful-Drupal/restful/wiki/Consuming-your-API) e.g. from a Javascript framework
* [Documenting your API](https://github.com/RESTful-Drupal/restful/wiki/Documenting-your-API)
* [Using the API from within Drupal](https://github.com/RESTful-Drupal/restful/wiki/Using-the-API-within-Drupal)

## Resource Endpoints

RESTful provides a number of resource endpoints out-of-the-box, and more are available in the supplied sub-modules. 

* [List of default endpoints (1.x)](Endpoints provided out-of-the-box (1.x))
* List of default endpoints (2.x) (coming)

### Filtering, sorting and pagination

* [filtering](Filtering-the-response)
* [sorting](Sorting-the-response)
* [pagination](Paginating-the-response)

### Creating custom endpoints

Defining your own RESTful resource plugin.

* [Overview](https://github.com/RESTful-Drupal/restful/wiki/1.-OVERVIEW-Defining-your-own-RESTful-resource-plugin-(2.x))
* [Resource plugin definition properties](Resource-plugin-definition-properties)

Docs for [version 1.x](1.-Defining-your-own-RESTful-plugin-(1.x))

### Public fields

* [defining the public fields (2.x)](2.-Defining-the-public-fields) — also see [1.x](2.-Defining-the-public-fields-(1.x))
* [Using process callbacks to modify field data](Using-process-callbacks-to-modify-field-data)
* [specifying available HTTP methods](Specifying available HTTP methods for each field) for each field (was `create_or_update_passthrough ` in 1.x)

Going deeper:
* [defining the endpoint's available routes (URLs)](Defining-the-endpoint's-available-routes-(URLs))

### OPTIONS and Resource discovery

* about a resource's [OPTIONS request](OPTIONS requests)
 
## Data providers

RESTful 2.x comes with numerous "data provider" classes. The data provider class abstracts the data access functionality from the resource class.

* [List of data providers](List of data providers (2x)) available "out of the box".
* [assigning a different data provider](Assigning a different data provider) for your resource
* [creating a custom data provider](Creating a custom data provider)

Example custom data providers:

* [access data from a secondary database](access data from a secondary database)
* [creating a URL alias lookup with DataProviderDbQuery](Look-up-a-URL-alias-mapping-with-DataProviderDbQuery)

## Formatters

* about RESTful's [response formatters](About response formatters)

## Authentication

* [Authenticating](3.-Authentication) with Drupal via REST

## Common scenarios & recipes

#### Users
* requesting the [current user](Obtaining-the-current-user) information ([also 1.x version](Obtaining-the-current-user-%5BRESTful-v1%5D))
* [registering a new user](https://github.com/RESTful-Drupal/restful/issues/450#issuecomment-95833318)
* [filtering users by role](Filtering-users-by-role)

#### Entities
* [saving an entity](Saving-an-entity-back-to-Drupal) back to Drupal
* using Drupal core's block visibility to [return entities visible at a specified path](Using-block-visibility)
* [Filter on taxonomy term name, instead of term ID](Filter-on-term-name)
* [custom field access control](Custom-field-access-control)

#### Client-side Frameworks
* [usage with Backbone.js](Usage-with-Backbone.js)
* [usage with EmberJS](http://anthonygore.com/running-headless-drupal-7-javascript-application-framework/) (3-part series)

#### Real Apps/Websites using RESTful module
**[ManyStories webportal](http://manystoriesoneheart.gr/)**
 - Using restful 7.x-2.x version of the module.
 - [Docs for the RESTful API](http://docs.manystoriesoneheart.gr/en/latest/restapi/)
 - [RESTful endpoint](http://manystoriesoneheart.gr/api)
 - [Source code (site specific)](https://github.com/manystories/manystories/tree/7.x-1.x/sites/all/modules/custom/manystories_rest)

## Edge cases

* working with "old-school" modules that directly add data to an entity (e.g. in node_load)? Read what do to [when a property isn't available](When a property isn't available).
* [Using a different field for URL ID](Using-a-different-field-for-URL-ID)
* Creating a resource that [takes data from a secondary database](Creating-a-resource-that-takes-data-from-a-secondary-database)

## Frequently asked questions

See the [FAQ](faq) section.

## When things go wrong

Check through [this list](When-things-go-wrong) to see if you've forgotten anything.