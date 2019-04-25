{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "comments like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "comments also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "comments are more like fruit",
        authorId: 11,
      }
    },
    posts: {
      1: {
        id: 1,
        title: "first post"
        body: "posts like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        title: "second post"
        body: "posts also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "third post"
        body: "posts are more like fruit",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        authoredCommentIds: [1, 3],
        authoredPostIds: [3, 5]        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredCommentIds: [2],
        authoredPostIds: [3, 5]
      }
    },
    friends: {
      17: {
        userId: 17,
        friendId: 2
      },
      18: {
        userId: 17,
        friendId: 2
      }
    },
    likes: {
      1: {
        authorId: 17
      },
      2: {
        authorId: 2
      }
    },
    postLikes: {
      10: {
        likerId: 27,
        postId: 1,
      },
      11: {
        likerId: 15,
        postId: 3,
      },
      12: {
        likerId: 35,
        postId: 2,
      },
    },
    commentLikes: {
      10: {
        likerId: 11,
        commentId: 1,
      },
      11: {
        likerId: 25,
        commentId: 1,
      },
      12: {
        likerId: 25,
        commentId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
    postForm: ["Post body cannot be blank"]
  },
  session: { currentUserId: 25 }
}