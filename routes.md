## HTML
    GET / StaticPagesController#root

## API Endpoints
### Session:
    POST "/api/psession" - Log in
    DELETE "/api/session" - Log out
### Business:
    GET "/api/businesses" - returns relevant business
    GET "/api/businesses/:id" - shows business
    POST "/api/businesses/" - create business
    PATCH "/api/businesses/:id" - update business
    DELETE "/api/businesses/:id" - delete business

### Review:
    DELETE "/api/reviews/:id" -deletes a review
    POST "/api/businesses/:id/reviews" - creates a review
    PATCH "/api/businesses/:id/reviews" -update a review

### Users:
    GET "/api/users/:id" -shows user page (not sure)
    POST "/api/users" -sign up
    PATCH "/api/users/:id" -update user 
    DELETE "/api/users/:id" -delete user 
### Photos:
    GET "/api/photos/:id" -shows photo
    POST "/api/photos" -create photo
    PATCH "/api/photos/:id" -update photo 
    DELETE "/api/photos/:id" -delete photo 

## Frontend:
	"/" => landing
	"/signup" => form
	"/login" => form
	"/search" => during search
	"/business/" => business index page
	"/business/:businessId" => business page
	"/business/:businessId/reviews/:reviewId/edit" => to edit a review"
	"/business/:businessId/reviews/new" => make a new review
	"/business/:businessId/photos/new" => add a new photo