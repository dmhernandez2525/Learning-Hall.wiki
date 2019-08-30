``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "blue_macaw",
        user_role: "student",
      },
      2: {
        id: 2,
        username: "blue_toucan",
        user_role: "student",
        authoredCourse: [1],
        authoredModule: [1],
        authoredTask: [1],
        preferred_name: "blue",
      }
    },
    course: {
      1: {
        id: 1,
        name: "Awesome 101",
        authorId: 2,
      },
      2: {
        id: 2,
        name: "Awesome "201",
        authorId: 2,
      },
      3: {
        id: 3,
        name: "Awesome 301",
        authorId: 2,
      }
    },

    module: {
      1: {
        id: 1,
        name: "Awesome day 1",
        authorId: 2,
        courseId: 1,
      },
      2: {
        id: 2,
        name: "Awesome day 2 ",
        authorId: 2,
        courseId: 1,
      },
      3: {
        id: 3,
        name: "kinda awesome",
        authorId: 2,
        courseId: 2,
      },
      4: {
        id: 4,
        name: "Now Awesome",
        authorId: 2,
        courseId: 3,
      }
    },

    task: {
      1: {
        id: 1,
        name: "day 1",
        authorId: 2,
        moduleId: 1,
        completed: false,
        duration: 20,
        body: "mark down file",
      }
      },
      2: {
        id: 2,
        name: "day 101",
        authorId: 2,
        moduleId: 2,
        completed: false,
        duration: 61,
        body: "mark down file",
        }
      },
      3: {
        id: 3,
        name: "day 201",
        authorId: 2,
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
  session: { currentUserId: 25 }
}
```