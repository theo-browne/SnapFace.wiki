```js
{
  entities: {

   posts: {
      1: {
        id: 1,
        body: "on to Cincinatti",
        authorId: 1,
      },
      2: {
        id: 2,
        body: "Do your job",
        authorId: 2,
      },
      3: {
        id: 3,
        body: "Good team win",
        authorId: 1,
      }
    },
    users: {
      1: {
        id: 11,
        username: "bill",     
      },
      2: {
        id: 2,
        username: "Belichick",
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Next Question"
        authorId: 1,
        postId: 1,
        parent_comment_id: null
      },
      2: {
        id: 2,
        body: "Next Question"
        authorId: 1,
        postId: 1,
        parent_comment_id: null
      }
    },
    reactions: {
      1: {
        reaction_type: "Love"
        userId: 1,
        reactedId: 2,
      },
      2: {
        reaction_type: "Sad"
        likerId: 2,
        reactedId: 1,
     },
     friends: {
      1: {
        id: 1,
        userId: 1,
        friendId: 2,
      },
      2: {
        id: 1,
        userId: 2,
        friendId: 1,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```