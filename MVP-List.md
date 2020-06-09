***
## Heroku
* Create Heroku app
* Make initial push
>*Due: 6/1/2020*
***
## Client User Authentication
* Users can sign up and sign in as client
* Creating a new task or viewing current tasks requires signing in as a client type user
* Demo login option provided
>*Due: 6/2/2020*
***
## Client Profile
* When logged in, client nav menu includes links to My Account profile page
* Profile page allows client to edit contact info, password, profile picture, and view transaction history.
>*Due: 6/3/2020*
***
## Task Form
* Clients can create new tasks
* Clients can select an artist to commission
* Artists options are provided based on the task type
* Artist options can be sorted
>*Due: 6/8/2020*
***
## Tasks
* Upon creation of task, a task page is created showing the task information
* Client can edit the task
* Clients can mark a task as completed
* When logged in, client nav menu includes links to My Tasks
* My Tasks page includes all tasks, divided by completion status, sorted by date created
>*Due: 6/9/2020*
***
## Task Review Form
* After client marks task as completed, a modal w/review form appears
* Review form prompts client to rate how artist performed on the particular task
>*Due: 6/10/2020*
***
## Production README
* Describe stack
* List features
>*Due: 6/11/2020*
***
## BONUS: Artist Profile
* Each artist has a profile page
* A portfolio tab shows work samples for each type of task they can perform
* An about page gives a background on the artist
* Setup s3 for aws
>*ET: 1 day*
***
## BONUS: Payment Gateway
* Create sandbox PayPal business account
* Create add payment option form and add to client account page
* Payment method is verified using the PayPal API (and added to a payment_options table in the db)
* When creating a new task, client is prompted to select or create a payment method or just enter a CC num
* When task is created, client is charged for the sum (through PayPal Sandbox) and receives and confirmation
>*ET: 2 days*
***
## BONUS: Live Chat
* Add live chat feature to tasks page for client & artist to communicate
* Implement using web sockets
* Add chat bots with scripted behavior
* Save chat messages to database (add messages table to db)
>*ET: 2 days*
***
## BONUS: Email Notifications
* Send transactional emails using Sendgrid webhooks
* Add notifications section to account page
* Add email account verification (add email_verified col to users table)
>*ET: 2 days*
***
## BONUS: Artist Portal
* Artists can join the site as volunteers
* The new artist form requires that they pick the type of art tasks they would like to do
* For each art task they pick, they need to provide at least one link to an image of their work
* Artists have a profile page that they can customize
* Artists have an account page that includes a tab for connecting an online banking or paypal account
>*ET: 2 days*
***

> ### TaskRabbit
> * Choose a task
> * Provide task details
> * Select price & confirm
> * Get assigned a tasker
> * Bonus: Become a Tasker
> * Bonus: Fake Payment & Billing
>
>https://open.appacademy.io/learn/swe-in-person/full-stack-project/mvp-checklist