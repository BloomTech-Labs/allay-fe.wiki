# Welcome to the allay-fe wiki!

We are a platform that aims to relieve stress for students by providing a dashboard where students and alumni can talk about their job seeking experience. We do this by allowing alumni to leave reviews, post about job interviews, and share salaries. Additionally, we aim to provide basic social networking between students and hired alumni.

# To Run This Application Locally:
* Clone repo locally using git
* Install dependencies using `npm i` inside root folder
* Open code in editor
* Create .env.local file in root folder, then add this code to send requests to correct back-end:
```
REACT_APP_databaseURL=https://labs21-allay-be.herokuapp.com/api
REACT_APP_NODE_ENV=<production> OR <development>
```
* Once saved, in terminal run `npm start`

# Deployment
Allay is currently deployed on [Heroku](https://labs21-allay-fe.herokuapp.com/).
See the TL for Allay to get access to the email and password for the Allay Heroku account.
Currently, these are the settings for deployment:
* Master branch will automatically deploy on merge
* A staging branch will automatically be deployed on the creation of a pull request to master

# Contributing
When contributing to this repository, please first discuss the change you wish to make via issue, email, or any other method with the owners of this repository before making a change.

Please note we have a code of conduct. Please follow it in all your interactions with the project.

## Issue/Bug Request
### If you are having an issue with the existing project code, please submit a bug report under the following guidelines:

* Check first to see if your issue has already been reported.
* Check to see if the issue has recently been fixed by attempting to reproduce the issue using the latest master branch in the repository.
* Create a live example of the problem.
* Submit a detailed bug report including your environment & browser, steps to reproduce the issue, actual and expected outcomes, where you believe the issue is originating from, and any potential solutions you have considered.

## Feature Requests
We would love to hear from you about new features which would improve this app and further the aims of our project. Please provide as much detail and information as possible to show us why you think your new feature should be implemented.

## Pull Requests
If you have developed a patch, bug fix, or new feature that would improve this app, please submit a pull request. It is best to communicate your ideas with the developers first before investing a great deal of time into a pull request to ensure that it will mesh smoothly with the project.

### Remember that this project is licensed under the MIT license, and by submitting a pull request, you agree that your work will be, too.

## Pull Request Guidelines
* Ensure any install or build dependencies are removed before the end of the layer when doing a build.
* Update the README.md with details of changes to the interface, including new plist variables, exposed ports, useful file locations and container parameters.
* Ensure that your code conforms to our existing code conventions and test coverage.
* Include the relevant issue number, if applicable.
* You may merge the Pull Request in once you have the sign-off of two other developers, or if you do not have permission to do that, you may request the second reviewer to merge it for you.

## ESLint && Prettier
* Configuration is already set up
* Team members must download prettier && ESLint as a VScode plugin
for more information on changing the config files visit: https://lambda-school-labs.github.io/labs-guides/topics/eslint-prettier-setup/

## Attribution
These contribution guidelines have been adapted from this good-Contributing.md-template.

## Documentation
See [Backend Documentation](https://github.com/Lambda-School-Labs/allay-be) for details on the backend of our project.
