# Backend Routes

## HTML
* `get / StaticPagesController#root`

## `users`
* `post api/users` create new user
* `get api/users/:userId` returns user data
* `patch api/users/:userId` edits user data
* `get /api/users/:userId/verification` verifies user password

## `session`
* `post /api/session` login
* `delete /api/session` logout

## `tasks`
* `get /api/users/:userId/tasks` returns data for tasks created by user
* `get /api/tasks/:taskId` returns task data
* `post /api/tasks` create new task
* `patch /api/tasks` updates a task

## `task_types`
* `get /api/task_types` returns data for all task types
* `get /api/task_types/:taskTypeId` returns task type data
* `get /api/task_types/:taskTypeId/artists` returns artists who can perform this type of task
* `get /api/task_types/:taskTypeId/reviews` returns reviews for artists who can perform this type of task

## `reviews`
* `get /api/users/:userId/reviews` returns all reviews for a user
* `get /api/reviews/:reviewId` returns review data
* `post /api/reviews` create new review
* `patch /api/reviews/:reviewId` update a review

Notes:
* Reviews are exclusively for completed tasks by design
* Task types are not polymorphic, because the table would potentially need to hold a large amount of user ids. Instead there is a separate joins table artist_task_type, in which there will be a new record to join an artist with each of their task type associations.