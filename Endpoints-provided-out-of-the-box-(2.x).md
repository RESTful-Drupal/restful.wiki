The RESTful module and the RESTful example modules provide the following endpoints. Some of these can be enabled or disabled in your Drupal site's config at `admin/config/services/restful`

URL | Description
:------------- | :-------------
api | API discovery
api/v1.0/users | export the "User" entity
api/login | login a user and return a JSON along with the authentication cookie
api/file-upload | file upload wrapped with RESTful
api/session/token | Export the CSRF token unique for each user (cookie authentication)

RESTful example sub-module

URL | Description
:------------- | :-------------
api/v2.1/articles | View a list of articles
api/v1.0/variables | View a list of all site variables
api/v1.0/tags | View a list of tags

Token Authentication sub-module

URL | Description
:------------- | :-------------
api/refresh-token | Refresh the authentication token
api/login-token | Authenticate a REST call using a token
