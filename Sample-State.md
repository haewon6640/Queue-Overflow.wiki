```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "When should I use Redux for my project?",
        body: "I'm wondering when I should and shouldn't use Redux for my single-page react project",
        askerId: 25,
      },
      2: {
        id: 2,
        title: "Am I a bad coder?",
        body: "I never comment my code, is that bad?",
        askerId: 31,
      },
      3: {
        id: 3,
        title: "What tech stack is stack overflow built using?",
        body: "above"
        askerId: 5,
      }
    },
    users: {
      5: {
        id: 5,
        username: "red_baron",       
      },
      25: {
        id: 25,
        username: "fighting_bishop",
      }
    },
    votes: {
        1: {
           id: 1, 
           voterId: 5,
           questionId: 1,
           vote: true,
        },
        2: {
           id: 2, 
           voterId: 25,
           questionId: 1,
           vote: false,
        },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```