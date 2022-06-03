# API-ROUTES

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Movies

* A logged in user may read lists of movies
  * `GET` /movies
  * `GET` /movies/:id (gets a page on an individual movie)

## Reviews

* A logged in user may read, add, edit and delete reviews
  * `POST` /movies/:id  (Posts a new review)
  * `PUT/PATCH` /movies/:id/

## Categories/Genres

* A logged in user may read lists of movies by genre
  * `GET` /movies/:genreId (renders a list of movies by their genre ID)



## Movie Shelves