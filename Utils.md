# Utils
A set of utility functions to use throughout the app.

## PrivateRoute.js
A higher order component that takes in a component and props, and returns a new Route only if a token exists in localstorage. If token does not exist, returns a redirect component to the root url.

## axiosToDS.js
Returns a axios promise to make requests to the DS Allay base URL _https://allay23-staging-ds.herokuapp.com/_.