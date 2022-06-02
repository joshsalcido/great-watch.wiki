# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
    - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
       password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   - When I'm on the /login page:
     - I would like to be able to enter my email and password on a clearly laid out form.
     - I would like the website to log me in upon successful completion of the lob-up form.
       - So that I can seamlessly access the site's functionality
   - When I enter invalid data on the log-up form:
     - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
    password).
       - So that I can try again without needing to refill forms I entered valid data into.

### Demo User 

## `Read`

### Movies/Reviews

- As a user, I want to be able to see a movie and it's details along with reviews on a page.

Acceptance Criteria:

- The user can click a link to view the movie page.
- When the user browses to the movie page, the movie's details and reviews other users have posted are rendered.
- The movie page displays an average user rating for the movie
- The page displays a button that lets users add the movie to a shelf of their choice

-----------------------------------------------------------------------------------

### Shelves

- As a user, I want to see my movie shelves displayed on a page and navigate between them

Acceptance Criteria:

- User can see all their shelves displayed on the page
- User can navigate between each shelf to view their contents

## Create

### Reviews

- As a user, I want to be able to post a new review for movies I have seen.

Acceptance Criteria:

- The movie page displays an option to post a review for other user to see.
- The new review is posted without having to refresh the page.
- A create button will reveal a form with fields for new review.
- A user can rate the movie out of 5
- The form will display errors for the user when form validation criteria is not met.
- A cancel button will hide the review form
- A user can create one review per movie

----------------------------------------------------------------------------------------

### Shelves

- As a user, I want to be able to create custom shelves for movies

Acceptance Criteria:

- User can create new table with movies they select to fill the data of the table
- Shelves are populated with movies users add via "add movie" button
- User can name the shelf whatever they like
- User can have as many movies in a shelf as they like

## Update

### Reviews

- As a user, I want to be able to update a review I have posted

Acceptance criteria:

- An update button that reveals a form the user can edit their review with
- A cancel button that will hide the form and cancel the operation
- User can update their rating
- The form has the same validation criteria as the original review form

----------------------------------------------------------------------------

### Shelves

- As a user, I want to be able to update shelves that I create

Acceptance criteria:

- Movies added to my shelf should appear/be removed instantly
- User can change their shelf name
- User can delete the shelf

## Delete

### Reviews

- As a user, I want to be able to delete reviews I have left on a movie

Acceptance criteria:

- User can delete a review from a movie's page and the review is instantly removed
- The rating is also removed and the score is updated
- The page will ask the user to confirm their deletion request
- The page will allow a user to create another new review

------------------------------------------------------------------------------------

### Shelves

- As a user, I want to be able to delete shelves from my list of shelves

Acceptance criteria:

- User can delete a shelf of their choice and the movies are also deleted
- User can delete movies from their shelves
- When a user deletes a shelf, the page does not need to reload
- The page will ask the user to confirm their deletion request


### Create more for other two features





