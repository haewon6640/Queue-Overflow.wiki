# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `questions`
+ `GET /api/questions` - returns relevant questions (filtered by `data`/`params`)
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id` - edit a question
+ `DELETE /api/questions/:id` - remove a question

### `votes`
+ `POST /api/votes` - vote for a question
+ `DELETE /api/votes/:id` - unvote the question

Note: likes does not include a `GET` route because we will have these routes render the `api/questions/show.json.jbuilder` view. See [Sample State](sample-state). 