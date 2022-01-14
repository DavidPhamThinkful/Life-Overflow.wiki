# User-facing routes

## `/login`
### Log in page
This page displays a log in form

  * `GET /login`

  * `POST /login`

## `/signup`
This page displays a signup form.

### Sign up page
  * `GET /signup`

  * `POST /signup`

## `/`

This page displays the ten most recent questions, as well as a navigation bar with login/signup or logout buttons. Each question has an update and delete button if it belongs to the currently logged in user. Any user can select a question and be redirect to the questions page.

  * `GET /`


## `/questions/new`


This page displays a form with which a logged in user can craft a new question, as well as a navigation bar with logout button.


  *  `POST /questions/new`

## `/questions/:id`

This page displays individual questions with associated answers and votes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the question, this page also displays an update and delete button. Logged in users can post answers on this page, and can vote on the answer. The logged in owners of those answers can update or delete them. Logged in users can change or remove their vote.

  * `GET /questions/:id`

  * `POST api/questions/:id/answers/`

  * `PUT api/answers/:id`

  * `DELETE api/answers/:id`

  * `POST api/answers/:id/votes`

  * `PUT api/votes/:id`

  * `DELETE api/votes/:id`