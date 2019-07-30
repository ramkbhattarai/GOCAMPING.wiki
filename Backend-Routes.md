Users
* GET /api/users/user_id -show page
* POST /api/users - sign up
------------------------------------------------

Session
* POST /api/session - log in
* DELETE /api/session -log out
--------------------------------------------

Sites
* GET /api/sites -sites index
* GET /api/sites/sites_id -site show
* POST /api/sites - create the hosting site
* PATCH /api/sites/site_id -update the site
* DELETE /api/sites/site_id -delete the site
--------------------------------------------------

Booking
* GET /api/bookings/booking_id -show bookings
* POST /api/sites/site_id/booking -create booking page
* DELETE /api/booking/site_id -cancel booking
-------------------------------------------------------------------

Review
* POST /api/sites/sites_id/reviews -create review of site
* PATCH /api/reviews/review_id - update or change the review
* DELETE /api/reviews/review_id - delete review
---------------------------------------------------------------------

Photos
* POST /api/sites/photos -create photos
* GET /api/site/photos/photo_id -show photo