# Actions
## Index.js
A file to import all action creators from authActions.js, reviewActions.js, companyActions.js, and userActions.js and export them so that you dont need to look through all four files to find correct action creator.

## AuthActions.js
Actions for authenticating a user, includes the 'login' and 'signup' action creators.

The 'login' action creator dispatches the 'LOGIN_START' action, then makes a POST request to '/auth/login'

Sends:
