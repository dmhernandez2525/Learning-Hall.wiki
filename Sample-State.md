``` javascript
{
  entities: {
    course: {
      1: {
        id: 1,
        name: "Awesome 101",
      },
      2: {
        id: 2,
        name: "Awesome "201",
      },
      3: {
        id: 3,
        name: "Awesome 301",
      }
    },

    module: {
      1: {
        id: 1,
        name: "Awesome day 1",
        courseId: 1,
      },
      2: {
        id: 2,
        name: "Awesome day 2 ",
        courseId: 1,
      },
      3: {
        id: 3,
        name: "kinda awesome",
        courseId: 2,
      },
      4: {
        id: 4,
        name: "Now Awesome",
        courseId: 3,
      }
    },

    task: {
      1: {
        id: 1,
        name: "day 1",
        moduleId: 1,
        completed: false,
        duration: 20,
        body: "mark down file",
      }
      },
      2: {
        id: 2,
        name: "day 101",
        moduleId: 2,
        completed: false,
        duration: 61,
        body: "mark down file",
        }
      },
      3: {
        id: 3,
        name: "day 201",
        moduleId: 3,
        completed: false,
        duration: 300,
        body: "mark down file",
      }
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    taskBody: ["Task body cannot be blank"],
  },
  session: {
    currentUser{ 
               id: 2,
               username: "blue_toucan",
               user_role: "student",
               preferred_name: "blue",
               }
    },
}
```