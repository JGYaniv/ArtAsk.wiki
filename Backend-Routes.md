# Backend Routes

## HTML
* `get / StaticPagesController#root`

## `users`
* `post api/users` create new user
* `get api/users/:userId` returns user data
* `patch api/users/:userId` edits user data

## `session`
* `post /api/session` login
* `delete /api/session` logout

## `tasks`
* `get /api/users/:userId/tasks` returns data for tasks created by user
* `get /api/tasks/:taskId` returns task data
* `post /api/tasks` create new task
* `update /api/tasks` updates a task

## `task_types`
* `get /api/task_types` returns data for all task types
* `get /api/task_types/:taskTypeId` returns task type data

## `reviews`
* `get /api/tasks/:taskId/reviews` returns data for reviews of performed tasks
* `get /api/reviews/:reviewId` returns review data
* `post /api/reviews` create new review
* `update /api/reviews/:reviewId` update a review