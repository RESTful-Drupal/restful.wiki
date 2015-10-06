For a full example app which uses Backbone.Marionette to connect to a RESTful Drupal instance, check out [todo_restful](https://github.com/infiniteluke/todo_restful).

## Implement parse()

RESTful.module responses contain a `data` element, which contains the model data. Backbone.js by default assumes the entire response will be the model data, so your models and collections will need to implement the `parse()` method, to give Backbone just the response's `data` element.

###### Example user resource response

```json
{
  "data": [
    {
      "id": "5",
      "label": "Barry",
      "self": "http://drupalsite.local/api/v1.1/users/5",
      "mail": "barry@testing.com"
    }
  ],
  "self": {
    "title": "Self",
    "href": "http://drupalsite.local/api/v1.1/users/5"
  }
}
```

###### Example Backbone.js model

```js
var User = Backbone.Model.extend({
  urlRoot : function() {
    return restBasePath + '/api/users/';
  },

  // Modify the response that RESTful.module gives us.
  parse: function(response, options) {
    if (response.data) {
        // RESTful sends models buried inside a data element.
        return response.data[0];
    }
    return response;
  },

});
```

###### Example Backbone.js collection

```js
var Users = Backbone.Collection.extend({
  
  model: User,
  
  url : restBasePath + '/api/users/',

  // RESTful sends models buried inside a data element.
  parse: function(response) {
    return response.data;
  },
});

```