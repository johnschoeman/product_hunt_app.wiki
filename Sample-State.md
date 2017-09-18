```javascript
// entities
//   -all posts
//   -post details
//   -comments
//   -reviews
//   -user details
//   -topics
//
// ui
//   -current post: 17
//   -current user: 5
//
// session
//   -user
//
// errors
//   -session
//   -comment form
//   -post form

let state = {
  entities: {
    posts: {
      1: {
        id: 1,
        name: "Post 1 name",
        headline: "Post 1 headline",
        image_url: "image_url",
        author_id: 11,
        topics: [...topics],
        upvote_count: 42,
        comment_count: 12,
        current_user_upvoted: false,
        website_url: "www.example.com",
        created_at: 'date-time'

      },
      2: {
        id: 1,
        name: "Post 2 name",
        headline: "Post 2  headline",
        author_id: 32,
        ...
      }
    },

    post: {
      id: 173,
      name: "Post 173 name",
      headline: "Post 173 headline",
      image_url: "image_url",
      author_id: 11,
      maker: { userobj },
      hunter: { userobj },
      topic: 'some topic',
      subtopics: [1,2,3],
      upvotes: 42,
      current_user_upvoted: false,
      product_of_the_day: 2,
      website_url: "www.example.com",
      related_products: [...products], //ordered at model level
      featured: 'date-time',
      media_urls: [...urls], //ordered at model level

      reviews: [...reviews], //ordered at model level

      discussion: [...comments] //ordered at model level
    }

    topics: {
      1: {
        id: 1,
        title: "tech"
      },

      2: {
        id: 2,
        title: "drones"
      }
    }

    comments: {
      1: {
        id: 1,
        body: "Comment 1 body",
        comment_parent: { commentobj },
        post: { postobj },
        user: { userobj },
        likes: 165,
        link_url: "link_url",
        author_is_maker: true/false

      }
      2: {
        id: 2,
        body: "comment 2 body"
        ...
      }
    },

    user: {
      id: 17,
      username: 'username',
      headline: 'three word phrase',
      upvotes: [...posts],
      submitted: [...posts],
      made: [...posts],
      topics: [...topics],
      collections_made: [...collections],
      followed_collections: [...collections]
    }

    reviews: {
      1: {
        id: 1
        body: "Review one",
        ...
      }
    },

    search: {
      search_term: "mac apps",
      user_results: [...users],
      post_results: [...posts],
      collection_results: [...collections]
    }

  },

  ui: {
    loading: true/false,
    current_post: 173,
    current_topic: 3,
    current_user: 17
  },

  session: {
    user: {
      name: "current user name",
      image_url: "image_url"
    }
  },

  errors: {
    session: ['must be logged in to see form'],
    new_post_form: ['post name can\'t be blank'],
    new_comment_form: ['comment can\'t be blank']
  }
};

```