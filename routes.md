## HTML
    GET / StaticPagesController#root

## API Endpoints
### Session:
    GET "/api/psession" - Log in
    DELETE "/api/session" - Log out
### Business:
    GET "/api/businesses" - returns relevant business
    GET "/api/businesses/:id" - shows business

### Review:
    DELETE "/api/reviews/:id" -deletes a review
    POST "/api/businesses/:id/reviews" - creates a review
    PATCH "/api/businesses/:id/reviews" -edits a review

### Users:
    GET "/api/users/:id" -shows user page 
    POST "/api/users" -sign up
    PATCH "/api/users/:id" -update user 

## Frontend:
	"/" => landing
	"/signup" => form
	"/login" => form
	"/search" => during search
	"/biz/business_id" => business page
	"/biz_user_photos" => add photo for a business
	"/biz/reviews/:reviewId/edit" => to edit a review"
	"/biz/reviews/new" => make a new review
	"/biz/photos/new" => add a new photo