# Component Tree

# Dashboard
## /AdminButtons
### BlockButton.js
A button that appears on the ReviewCard.js modal if the user's 'admin' status is true. Lets the admin block a user by toggling the user's 'blocked' status to true/false.

If clicked an alert dialog will appear, then the admin can either cancel or block/unblock a user. Sends a PUT request to the `/users/${userId}/bind` endpoint which toggles the 'blocked' column to true/false.

### ContentButton.js
A button that appears on the ReviewCard.js modal if the user's 'admin' status is true. Lets the admin delete any review posts.

If clicked an alert dialog will appear, then the admin can either cancel or delete a review. Sends a DELETE request to the `/users/${userId}/reviews/${reviewId}` endpoint which is only accessible to admins and users that want to delete their own reviews.

## /Forms
### AddCompanyForm.js
A form to add a company to the back-end table of companies already stored. Only accessible from the '/dashboard/add-review' route.

On successful submission, sends user back to '/dashboard/add-review' route.

Sends: 
```
{
  company_name: "new company",
  domain: "company.com",
  size_range: "51-200",
  hq_city: 'city',
  state_id: 23
}
```

### FormController.js
This form controller is rendered when the 'add review' button on the dashboard is clicked. The form controller asks whether the user would like to submit a interview review or company review, or cancel. If a review is clicked, it sets the appropriate review variable to true, and will show either the InterviewForm.js or CompanyReviewForm.js component.

### InterviewForm.js
This form component will render if the interview review option is chosen in the '/dashboard/add-review' route. Inputs will show in groups or individually one at a time. Each set is controlled by a tag state, time function, and routing function to control the messaging style form.

Once the submit button is clicked, it will route back to '/dashboard'

Sends:
```
{
    job_title: "Full Stack Developer",
    city: "Los Angeles",
    state_id: 5,
    company_name: "Twitch",
    phone_interview: false,
    resume_review: false,
    take_home_assignments: false,
    online_coding_assignments: false,
    portfolio_review: false,
    screen_share: true,
    open_source_contribution: false,
    side_projects: false,
    comment: "What is Lorem ipsum?",
    difficulty_rating: 4,
    salary: "1234567",
    review_type_id: 2,
    overall_rating: 3,
    offer_status_id: "2"
}
```

### CompanyReviewForm.js
This form component will render if the company review option is chosen in the '/dashboard/add-review' route. Inputs will show in groups or individually one at a time. Each set is controlled by a tag state, time function, and routing function to control the messaging style form.

Once the submit button is clicked, it will route back to '/dashboard'

Sends:
```
{
    work_status_id: 1
    job_title: "Software Geniius"
    city: "Nashville"
    state_id: 42
    start_date: 2010
    end_date: 2012
    company_name: "Facet Biotech"
    comment: "What is Lorem ipsum?"
    typical_hours: 50
    salary: 6000
    review_type_id: 1
    overall_rating: 3
}
```

### EditInterviewForm.js
This form component will render if a user clicks the edit review icon on the modal of their own review. Displays on the route '/dashboard/interview/:id'.

On successful submission routes the user back to '/dashboard'

Only sends changed inputs(i.e. user only wants to change their comment):
```
{
  id: //id of review,
  comment: 'This is a changed comment'
}
```

### EditReviewForm.js
This form component will render if a user clicks the edit review icon on the modal of their own review. Displays on the route '/dashboard/review/:id'.

On successful submission routes the user back to '/dashboard'

Only sends changed inputs(i.e. user only wants to change their job title):
```
{
  id: {/* id of review */},
  job_title: 'Engineer 2'
}
```
### ProgressHeader.js
This component renders at the top of the '/dashboard/add-review' route. Shows progress completed based on the amount of inputs completed in either review process.

## /UserProfile
### ProfilePage.js
Rendered on the '/profile/:id' route to display either the currently logged in user's profile, or the profile of a user who created a review. If the id in localstorage and the id in the url match, it will display the edit profile icon in the top right. Also displays the ProfilePageReview.js component below a user's profile.

### ProfilePageReview.js
Rendered on the '/profile/:id' route. Displays reviews written by the user who's id is displayed in the url.

### EditUserProfile.js
Rendered on the '/profile/:id/edit' route and is only available if the localstorage id matches the url id. This form will autofill all inputs based on the user's information. User's can change any of these inputs to update their profile.

On successful submission routes the user back to '/profile/:id' 

Sends:
```
{
  cohort: "FT-27"
  contact_email: null
  dribble: null
  email: "something@something.com"
  employed_company: null
  employed_remote: false
  employed_start: null
  employed_title: null
  field_of_study: null
  first_name: "John"
  github: null
  graduated: null
  highest_ed: null
  last_name: "Doe"
  linked_in: null
  location: "undefined undefined"
  portfolio: null
  prior_experience: false
  profile_image: null
  resume: null
  slack: null
  tlsl_experience: false
  track_id: 2
}
```


***


## DashboardHome.js
Rendered on the '/dashboard' route after logging in. This is a parent component for Navbar.js and ReviewCard.js. 

Holds the useEffects with logic that control the filtering of reviews. Functions that allow changing the filters are passed in props to the Navbar.js component. On load, all review cards will be requested from the back-end to be mapped through based on filters.

## NavBar.js
Rendered on the '/dashboard' route and displays the Allay logo, a menu button as profile image, review filters, and a link to the '/dashboard/add-review' route.

The menu button image has links to the logged in user's profile, edit profile page, and to logout.

The review filters are controlled using the handleTrack and handleType functions. These functions utilize the props passed down from DashboardHome.js to change state arrays of track filters and review type filters.

## ReviewCard.js
Rendered on the '/dashboard' route and displays a single review with a popup modal on click. Also, contains the edit and delete buttons if the logged in user created the review. As well as admin buttons to delete the review and block the user.

On the modal the user image and name of the person who created it will be displayed, this can be clicked to be taken to their profile.

The company logos are obtained from a third party website called [Clearbit](https://clearbit.com/logo). It returns a logo based on a company name in the request url, like ``https://logo.clearbit.com/${review.logo}``.