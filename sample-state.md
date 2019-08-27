``` javascript
{
  entities: {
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

    task: {
      1: {
        id: 1,
        name: "Awesome 101",
        authorId: 2,
        moduleId: 2,
      },
      2: {
        id: 2,
        name: "Awesome "201",
        authorId: 2,
        moduleId: 2,
      },
      3: {
        id: 3,
        name: "Awesome 301",
        name: "Awesome 301",
        authorId: 2,
        moduleId: 2,
      }
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```