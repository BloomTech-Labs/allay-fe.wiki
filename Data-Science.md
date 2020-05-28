In files [InterviewForm.js](https://github.com/Lambda-School-Labs/allay-fe/blob/master/src/components/Dashboard/Forms/InterviewForm.js) and [CompanyReviewForm.js](https://github.com/Lambda-School-Labs/allay-fe/blob/master/src/components/Dashboard/Forms/CompanyReviewForm.js function called "sendInfoToDS" sends user comments to Data Science team for review and gives back info on how harmful/inappropriate the comments are, see data science documentations here ([LINK](https://allay23-staging-ds.herokuapp.com/docs#/))

`{data: {…}, status: 200, statusText: "OK", headers: {…}, config: {…}, …}
config: {url: "/check_review", method: "post", data: "{"work_status_id":"5","job_title":"front","start_d…t":"sdcscs","typical_hours":"40","salary":"3424"}", headers: {…}, baseURL: "https://cors-anywhere.herokuapp.com/https://allay23-staging-ds.herokuapp.com/", …}
data:
comment: "sdcscs"
flag: 0
score: 0.00030383397825062275
__proto__: Object
headers: {access-control-allow-origin: "*", connection: "keep-alive", content-length: "60", content-type: "application/json", date: "Thu, 28 May 2020 20:32:01 GMT", …}
request: XMLHttpRequest {readyState: 4, timeout: 0, withCredentials: false, upload: XMLHttpRequestUpload, onreadystatechange: ƒ, …}
status: 200
statusText: "OK"
__proto__: Object`