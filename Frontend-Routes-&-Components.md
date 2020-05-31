### Frontend Routes & Components

* `Root`
  * `App`
    * `HeaderNotifications`
      * `Route /` && `Route /dashboard` - anon func component written inline, instead of imported
      * `Route /tasks` - same as above
    * `Route /` when not logged in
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
    * `Route /` && `Route /dashboard` when logged in
      * `NavMenu`
      * `Route /dashboard/explore`
        * `TaskTypesSearch`
          * `TaskTypesGrid`
        * `TodoList` - bonus feature that analyzes text and recommends TaskType based on content
        * `RecommendedArtists` 
      * `Route /dashboard/active`
        * `ActiveTaskList`
      * `FooterMenu`
    * `Route /login`
      * `LoginPage`
        * `SignInOrUp` - prompts user if they want to log in or sign up
        * `Route /login-form
          * `LoginForm`
        * `Route /signup-form`
          * `SignupForm`
    * `Route /login`
      * `LoginForm`
    * `Route /signup`
      * `ClientSignupForm` - different from login form, since requires many additional inputs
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