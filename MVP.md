This is a clone of 500px. This app is for posting pictures and finding great photographers or clients.

**MVP List (estimated time to complete)**

1. User Auth (< 1 week) **CRUD {Read, Create, Destroy}**
    * Should allow a new user to be created in a form on a sign up page.
    * Should allow users to log in using their password.
    * Should redirect users who are not logged in to the sign up page when they try to reach a protected route.
    * Should optionally display login/signup buttons or logout button depending on if the user is logged in.
    * Should log a user out.
    * should include a demo user option
2. Heroku (1.5 weeks)
    * The site should be hosted on Heroku
    * It should be accessible publicly
    * the site should look the same across different browsers.
3. Production README (2 weeks)
    * Should be a README about the site.
    * Should highlight important features for recruiters.
4. Post Pictures (1 week) **CRUD {Read, Create, Update, Destroy}**
    * Allow a logged-in user to post a new photo. 
    * New photo information should persist to the database.
    * Allow a user to delete their own photos.
    * Page should be adequately styled.
5. Follows (1 week) **CRUD {Create, Destroy}**
    * Allow a logged-in user to follow a photographer. 
    * should be added to the users following, should add self to the followed photographer's followers. 
    * The followed photographer should display on the logged-in user's following page.
6. Home Feed (1.5-2 weeks)
    * Display's a logged-in user's home feed of photos. 
    * the page should be adequately styled.
7. Profile Page (1.5 weeks)
    * A logged in user can see their own profile or the profiles of other photographers. 
    * Allows a user to upload a profile picture of themselves. 
    * Displays correct information about the photographer or user. 
8. Bonus: Tags
    * A logged-in user can add tags to their own photos. 
    * Allows for adding and removing many tags. 
    * The page is adequately styled.
9. Bonus: Discover
    * A user can visit a discover page to find new content and creators. 
    * The page should be sorted by categories, styles and topics. 
    * The page should be adequately styled.
10. Bonus: Notifications
    * A user should be notified of new follows. 
    * A notification should be displayed in the header. 
    * The feature should be adequately styled.