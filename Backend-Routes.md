## HTML

-   `GET /`  `StaticPagesController#root`

## []()API Endpoints

### []()`users`

-   `GET /api/users/userId`  - returns the user information 
-   `DELETE` /api/users/userId`  - remove user from db
-   `POST /api/users`  - sign up

### []()`session`

-   `POST /api/session`  - log in
-   `DELETE /api/session`  - log out

### []()`course`

-   `GET /api/courses`  - returns relevant course (filtered by  `params(userId)`)
-   `POST /api/courses`  - creates a course
-   `PATCH /api/courses/:id`  - edit a course
-   `DELETE /api/courses/:id`  - remove a course

### []()`module`

-   `POST /api/modules`  - creates a module
-   `PATCH /api/modules/:id`  - edit a module
-   `DELETE /api/modules/:id`  - remove a module

### []()`task`

-   `POST /api/tasks`  - creates a task
-   `PATCH /api/tasks/:id`  - edit a task
-   `DELETE /api/tasks/:id`  - remove a task

### []()`likes`

-   `POST /api/tasks/:task_id/likes`  - like a task
-   `DELETE /api/tasks/:task_id/likes`  - unlike a task

Note: likes does not include a  `GET`  route because we will have these routes render the  `api/tasks/show.json.jbuilder`  view. See  [Sample State](https://github.com/dmhernandez2525/Brainy-Developer_Quick-Start-Academy_Learning-Hall/wiki/Database-Schema](https://github.com/dmhernandez2525/Brainy-Developer_Quick-Start-Academy_Learning-Hall/wiki/Database-Schema)).