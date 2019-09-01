
Frontend Routes

Our components are organized as follows:

- `Root`
	 - `App `
		- ` NavBar`
		- ` (main component goes here)`
		- `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

 1.   `/`
	    -   `about Component`
  
 2.   `/login`
	    -   `SessionForm`
  
 3.   `/signup`
	    -   `SessionForm`

 4.  `/users/:userId`
		-   `ProfileComponent`
			  -   `course index`

 5.  `/course/:courseId`
	    -   `course index`
			- `module index`
				- `task index`
				
 6.   `/task/:taskId`
	    -   `Task Show`
	    
 7.  `/course/new`
	    -   `courseForm`
    
 8.  `/module/new`
	    -   `moduleForm`
    
 9.  `/task/new`
	    -   `taskForm`

 10.   `/course/:chirpId/edit`
	    -   `courseForm`

 11.   `/module/:chirpId/edit`
	    -   `moduleForm`

 12.   `/task/:chirpId/edit`
	    -   `taskForm`