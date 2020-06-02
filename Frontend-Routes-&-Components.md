### Frontend Routes & Components

Component Structure:
* `Root`
  * `App`
    * (main component goes here)

Component Routes:
* `AuthRoute /splash`
  * `NavMenu`
    * `TaskTypesDropDown`
  * `Splash`
    * `SplashBanner`
    * `PopularProjects`
    * `FeaturedArtistSlide1`
    * `FeaturedArtistsCarousel`
    * `FeaturedArtistSlide2`
    * `LocationsMenu`
    * `AppCallToAction`
    * `ArtistTestimonials`
    * `SignUpCallToAction`
    * `TaskTypesGrid`
  * `FooterMenu`
* `ProtectedRoute /dashboard`
  * `NavMenu`
  * `Route /dashboard/explore`
    * `TaskTypesSearch`
      * `TaskTypesGrid`
    * `TodoList` - bonus feature that analyzes text and recommends TaskType based on content
    * `RecommendedArtists` 
  * `Route /dashboard/active`
    * `ActiveTaskList`
  * `FooterMenu`
* `Route /a/`
  * `Route exact /a/ SignInOrUp` - prompts user if they want to log in or sign up
  * `Route /a/login`
    * `LogIn`
  * `Route /a/signup`
    * `SignUp`
  * `Route /a/volunteer`
    * `Volunteer`
* `Route /tasks/new`
  * `NewTaskForm` - four step form
  * `Route /tasks/new/describe`
    * `DescribeTask`
  * `Route /tasks/new/select`
    * `SelectArtist`
  * `Route /tasks/new/time`
    * `SelectTime`
  * `Route /tasks/new/confirm`
    * `ConfirmForm`
* `Route /tasks/:taskId`
  * `TaskShow`
* `Route /tasks/:taskId/edit`
  * `TaskEdit`
* `Route /account`
  * `NavMenu`
  * `AccountPanel`
  * `Route /account/profile`
    * `AccountDetails`
  * `Route /account/profile/edit`
    * `EditAccountDetailsForm`
  * `Route /account/password`
    * `PasswordResetForm`
  * `Route /account/transactions`
    * `TransactionsHistory`
  * `Route /account/delete`
    * `DeleteAccountForm`