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

