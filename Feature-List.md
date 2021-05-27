# Feature List for Vertical Explorer
While logged in to Vertical Explorer, users will be able to perform the following actions.

## Create Profile
* Authentication required for access (users cannot view without an account).
* Users are prompted to login or create an account.
* Check for authentication when user lands on homepage.
* Login form requires a username/email and password.
* Creating an account is a separate form, which requires username, email and password.
* Login page will have a link to the create account page; and create account will also have a link to the login page.
* Once logged in, a user will see their profile displayed on the homepage.
## Edit Profile 
* A user may edit their profile by clicking on the 'Settings' menu item in the dropdown menu.
* On the `/settings` page, users may update their username, email and/or password.
* Upon clicking the 'Update' button, users will be redirected to the homepage.
## Delete Profile
* A user may delete their profile by clicking on the 'Settings' menu item in the dropdown menu.
* At the bottom of the `/settings` page, users may delete their account by clicking the 'Delete Profile' button.
* Upon deletion, users will be logged out and redirected to the landing/splash page.

## Create a Route
* Users may create routes by going to 'Routes' `/routes` in the dropdown menu, then selecting 'New Route'.
* Users will then be taken to a form that asks for a route's location, height, and difficulty.
  * Future versions of Vertical Explorer may include adding an image of the route, and marking the route as a favorite.
* Upon submission of the route, users will be redirected to the `/routes` page, where they can view and access these routes.
## Edit a Route
* Users may edit routes by going to 'Routes' `/routes` in the dropdown menu, then selecting the ellipsis icon in the upper, right corner of the route they wish to edit.
* The user will be taken to a form where they can edit their route.
* After clicking the 'Update' button, users will be redirected to their 'Routes' page, where their updated route will be displayed.
### Favorite a Route
* When users is creating or updating a route, they will be able to mark the route as a favorite.
* Favorite routes will be marked with a heart icon next to their name on the Routes page.
## Delete a Route
* Users may delete their route by clicking on the ellipsis icon in the upper, right corner of the route they wish to delete.
* Users will be taken to the edit route form.
* At the bottom of the form there will be a 'Delete Route' button that will delete that route.
* Upon deletion, users will be redirected to their 'Routes' page, where their deleted route will no long be displayed.

## Create a Climb
* Users may create climbs by going to 'Climb' `/climbs` in the dropdown menu, then selecting 'Climb'.
* Users will then be taken to a form that asks for to name the climb, routes climbed, and optional notes about the climb.
  * The selection of routes are imported from the user's created routes.
* Upon submission of the climb, users will be redirected to their profile `/`, where they can view and access their climbs.
## Edit a Climb
* Users may edit climbs by going to their Profile `/`, and then selecting the ellipsis icon in the upper, right corner of the climb they wish to edit.
* Users will be taken to a form where they can edit their climb.
* After clicking the 'Update Climb' button, users will be redirected to their Profile '/', where their updated climb will be displayed.

## Delete a Climb
* While on their profile, users may delete a climb by clicking on the ellipsis icon in the upper, right corner of the climb they wish to delete.
* Users will be taken to the edit climb form.
* At the bottom of the form there will be a 'Delete Climb' button that will delete that climb.
* Upon deletion, users will be redirected to their Profile `/`, where their deleted climb will no long be displayed.