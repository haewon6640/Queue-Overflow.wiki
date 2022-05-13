```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "When should I use Redux for my project?",
        body: "I'm wondering when I should and shouldn't use Redux for my single-page react project",
        posterId: 25,
        parentPostId: null,
        comments: [1,5,7]
      },
      2: {
        id: 2,
        title: "Am I a bad coder?",
        body: "I never comment my code, is that bad?",
        posterId: 31,
        parentPostId: 1,
        comments: [2,4,5]
      },
      3: {
        id: 3,
        title: "What tech stack is stack overflow built using?",
        body: "above"
        posterId: 5,
        parentPostId: null,
        comments: [3,6,9]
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
    comments: {
        1: {
           id: 1,
           body: "Redux should be used when your state is large",
           commenterId: 5,
           postId: 1,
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