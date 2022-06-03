# User-facing routes

## /login

#### Log in page

This page displays a log in form
  - GET /login
  - POST /login

## /signup
This page displays a signup form.

#### Sign up page
  - GET /signup
  - POST /signup

## /
This page displays our home page, as well as a navigation bar with login/signup or logout buttons. Logged in users can add movies into their shelves and add reviews.

  - GET /

## /movies
This page displays all of the movies

  - GET /movies

## /movies/:movieId
A page that renders information about a selected movie

  - Get /movies/:movieId
