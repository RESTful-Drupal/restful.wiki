RESTful defines a bunch of routes by default for each resource. For example, it provides GET and POST at your resource URL i.e.

```
GET http://drupalsite.com/api/v1.0/myresource
POST http://drupalsite.com/api/v1.0/myresource
```

These default routes are defined in `getControllers()` in the `RestfulBase` class, and can be overridden in your own resource class if needed.