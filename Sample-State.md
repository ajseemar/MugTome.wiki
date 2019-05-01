# Sample State
```javascript
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "comments like blueberries",
        authorId: 11,
        commentable_type: "post",
        commentable_id: 3
      },
      2: {
        id: 2,
        body: "comments also like blue potatoes",
        authorId: 25,
        commentable_type: "comment",
        commentable_id: 2
 
      },
      3: {
        id: 3,
        body: "comments are more like fruit",
        authorId: 11,
        commentable_type: "picture",
        commentable_id: 7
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
        authoredPostIds: [3, 5],
        authoredPictureIds: [1, 2, 3],
        authoredAlbumIds: [7, 23, 15],
        authoredLikeIds: [7, 4]
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredCommentIds: [2],
        authoredPostIds: [3, 5],
        authoredPictureIds: [11, 21],
        authoredAlbumIds: [7],
        authoredLikeIds: [4]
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
        authorId: 17,
        likeable_type: "comment",
        likeable_id: 2
      },
      2: {
        authorId: 2,
        likeable_type: "post",
        likeable_id: 3
      },
      3: {
        authorId: 2,
        likeable_type: "picture",
        likeable_id: 3
      }
    },
    pictures: {
      7: {
        userId: 17,
        albumId: 2
      },
      8: {
        userId: 3,
        albumId: 4
      }
    },
    albums: {
      1: {
        userId: 17
      },
      2: {
        userId: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
    postForm: ["Post body cannot be blank"],
    signup: ["First Name field cannot be blank", "Email is already taken"]
  },
  session: { currentUserId: 25 }
}