There are a number of common (and some not-so-common) issues that can trap even seasoned developers. If you're tearing your hair out, have a glance through the following potential issues. We've attempted to order them with the most likely problems first.

--
#### Did you empty caches and rebuild the registry?
Your new custom classes and RESTful plugins must be discovered by Drupal, and any resource endpoints they define must be stored in the menu cache.

```
$ drush rr
$ drush cc all
```

--
#### Have you patched the Entity API module?
RESTful requires that [entity.module](https://drupal.org/project/entity) be patched with https://drupal.org/node/2086225#comment-8768373.

--
#### Did you increment your new resource's version number?
If you're extending a resource that RESTful provides out-of-the-box (e.g. users) but you haven't incremented your version number, RESTful may not use your resource, instead using the default one. e.g. if you're extending RESTful's users v1.0, be sure to call yours users v1.1 or higher.