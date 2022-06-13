# API-ROUTES

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Movies

* A logged in user may read lists of movies
  * `GET` /movies
  * `GET` /movies/:id (gets a page on an individual movie)

## Reviews/Ratings

* A logged in user may read, add, edit and delete reviews/ratings
  * `POST` /movies/:id  (Posts a new review)
  * `PUT/PATCH` /movies/:id (Edit with an edit button)
  * `DELETE` /movies/:id (Delete with a delete button)

* A logged in user may read their own reviews/ratings (This feature appears on movie pages and shelf pages)
  * `GET` /movies/:id
  * `GET` /shelves/:id

## Shelves

* A logged in user can see their shelves displayed on their profile page
  * `GET` /shelves/:id

* A logged in user may read the contents of shelves they have created
  * `GET` /shelves

* A logged in user may add a movie to a shelf from the movie's page
  * `POST` /movies/:movieId

* A logged in user may delete a shelf they have created
  * `DELETE` /shelves/:shelfId