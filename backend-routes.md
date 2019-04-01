# Backend Routes 

## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users - returns the user information 
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### beers
* GET /api/beers returns relevant beers
* GET /api/beers/:id returns relevant beer
* POST /api/beers creates a new beer
* PATCH /api/beers/:id - edits a beer
* DELETE /api/beers/:id - removes a beer
### checkins/reviews
* GET /api/checkin returns relevant checkin/reviews
* GET /api/checkin/:id returns relevant checkin/reviews
* POST /api/checkin creates a new checkin
* DELETE /api/checkin/:id - removes a checkin
### comments
* GET /api/checkin/:checking_id/comments returns relevant comments
* POST /api/checkin/:checking_id/comments/:id creates relevant comment
* PATCH /api/checkin/:checking_id/comments/:id edits relevant comment
* DELETE /api/checkin/:checking_id/comments/:id deletes relevant comment
### toasts
* POST /api/checkin/:checking_id/toasts/:id creates relevant toast
* DELETE /api/checkin/:checking_id/toasts/:id delete relevant comment
### Breweries
* GET /api/breweries returns relevant breweries
* GET /api/breweries/:id returns relevant breweries
* POST /api/breweries creates a new breweries
* PATCH /api/breweries/:id - edits a breweries
* DELETE /api/breweries/:id - removes a breweries