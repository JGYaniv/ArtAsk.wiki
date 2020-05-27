### Frontend Routes

* `Root`
  * `App`
    * `NavMenu`
    * `Route path='/'`
      * `Splash`
    * `Route path='/login'`
      * `LoginForm`
    * `Route path='/signup'`
      * `SignupForm`
    * `Route path='/tasks/new'`
      * `TaskForm`
        * `DescribeTaskForm`
        * `SelectArtistForm`
        * `DateTimeForm`
        * `ConfirmForm`
    * `Route path='/tasks/:taskId'`
      * `TaskShow`
    * `Route path='/tasks/:taskId/edit'`
      * `TaskEdit`
    * `Route path='/users/:userId'`
      * `TaskIndex`
        * TaskIndexItem
  * `FooterMenu`