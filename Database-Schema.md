## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`preferred_name` | string | not null
`user_role` | string | not null
`pronunciation ` | string | 
​`authoredCourse` | integer |
​`authoredModule` | integer |
​`authoredTask` | integer |
--- 

## `course`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique​
`authorId`      | integer    | not null
--- 

## `module`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`authorId`      | integer    | not null
`courseId`      | integer    | not null
--- 


## `task`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`completed`      | boolean | not null, default: false
`duration`      | integer| not null
`body`      | text | not null
`authorId`      | integer    | not null
`moduleId`      | integer    | not null
--- 



/////ADD TO SAMPLE STATE
## `uplode`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`completed`      | boolean | not null, default: false
`file`      | ? | 
`authorId`      | integer    | not null
 

## `download`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null, indexed, unique
`completed`      | boolean | not null, default: false
`file`      | ? | not null
`authorId`      | integer    | not null
`taskId`      | integer    | not null
--- 

​