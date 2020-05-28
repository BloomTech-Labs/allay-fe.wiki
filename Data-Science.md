In files [InterviewForm.js](https://github.com/Lambda-School-Labs/allay-fe/blob/master/src/components/Dashboard/Forms/InterviewForm.js) and [CompanyReviewForm.js](https://github.com/Lambda-School-Labs/allay-fe/blob/master/src/components/Dashboard/Forms/CompanyReviewForm.js) function called "sendInfoToDS" sends user comments to Data Science team for review and gives back info on how harmful/inappropriate the comments are, see data science documentation here ([LINK](https://allay23-staging-ds.herokuapp.com/docs#/))

`{data: {…}, status: 200, statusText: "OK", headers: {…}, config: {…}, …}
`
`data:{`
    `comment: "sdcscs",`
    `flag: 0,`
   ` score: 0.00030383397825062275,`
   ` ...`
`}`