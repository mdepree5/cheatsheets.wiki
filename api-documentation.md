# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## cheatsheet post
* Anyone can view cheatsheets on its respective question page
    * `GET /api/cheatsheet/:id/`
* A logged in user may create a cheatsheet and seeing it populate directly on the page without causing a refresh/redirect.
  * `POST /api/cheatsheet/:id`
* A logged in user may edit their cheatsheet and see it change directly on the cheatsheet page without causing a refresh/redirect.
  * `PUT /api/cheatsheet/:id`
* A logged in user may delete their cheatsheet and see it be removed directly on the cheatsheet page without causing a refresh/redirect.
  * `DELETE /api/cheatsheet/:id`
