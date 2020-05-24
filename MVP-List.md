***
### step 01: Heroku
* Create Heroku app
* Make initial push
>*Due: 6/6/2020*
***
## step 02: User Authentication
* Clients can sign up and sign in
* Creating a new task requires signing in as a client type user
* Demo login option provided
>*Due: 6/7/2020*
***
## step 03: Task Form
* Clients can create new tasks
* Clients can select an artist to commission
* Artists options are provided based on the task type
* Artist options can be sorted
>*Due: 6/8/2020*
***
## step 04: Task Page
* Upon creation of task, a task page is created showing the task information
* Client can edit the task
* Clients can mark a task as completed
>*Due: 6/9/2020*
***
## step 05: Review Form
* After client marks task as completed, a modal w/review form appears
>*Due: 6/10/2020*
***
## step 06: My Tasks & Account Pages
* When logged in, client nav menu includes links to My Tasks & Account pages
* My Tasks page includes all tasks, divided by completion status, sorted by date created
* Account page allows client to edit account
>*Due: 6/13/2020*
***
## step 07: Artist Profile Page
* Each artist has a profile page
* A portfolio tab shows work samples for each type of task they can perform
* An about page gives a background on the artist
>*Due: 6/14/2020*
***
## step 07: Production README
* Describe stack
* List features
>*Due: 6/15/2020*
***
## BONUS: Payment Gateway
* Create sandbox PayPal business account
* Create add payment option form and add to client account page
* Payment method is verified using the PayPal API
* When creating a new task, client is prompted to select or create a payment method
* When task is created, client is charged for the sum (through PayPal Sandbox) and receives and confirmation
>*ET: 2 days*
***
## BONUS: Live Chat
* Add live chat feature to tasks page for client & artist to communicate
* Implement using web sockets
* Add chat bots with scripted behavior
* Save chat to database when component unmounts (add messages table to db)
>*ET: 2 days*
***
## BONUS: Email Notifications
* Send transactional emails using Sendgrid webhooks
* Add notifications section to account page
* Add email account verification and "verified_email" column to users table with a default value of false
>*ET: 2 days*
***