# Testing in Allay
Allay currently uses the third party testing library [cypress.io](cypress.io). 

We chose cypress for its flexibility and ease of use. Cypress has amazing UI tools that lets us see our tests running in real time, which relieves a lot of headaches.

## Installation
* Firstly, have Allay running locally on localhost:3000
* Open the cypress testing software by typing `npm run cy:open` in your terminal
* Once the cypress software opens you will be able to run individual tests or all tests at once.

## Updating Code Climate
* Type `npm run cypress:coverage` in your terminal. This will take a long time to run!