```
{
  entities: {
    books: {
      1: {
        id: 1,
        title: "The Crying of Lot 49",
        author_id: 33,
        likes: 49,
        current_user_likes: false
      },
      2: {
        id: 2,
        title: "The Brothers Karamazov",
        author_id: 18,
        likes: 66,
        current_user_likes: false
      },
      3: {
        id: 3,
        title: "The Hitchhiker's Guide to the Galaxy",
        author_id: 25,
        likes: 42,
        current_user_likes: true
      }
    },
    bookshelves: {
      read: { [array of books] },
      currently_reading: { [array of books] },
      want_to_read: { [array of books] }
    },
    reviews: {
      1: {
        id: 28,
        body: "Book was pretty schweet.",
        user_id: 25,
        likes: 348,
        comments: 32,
        current_user_likes: true
      },
      2: {
        id: 23,
        body: "Book was pretty positively enchanting.",
        user_id: 25,
        likes: 348,
        comments: 24,
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "push.kin",
        img_url: "https://www.shutterstock.com/image-illustration/fyodor-dostoyevsky-caricature-russian-writer-1821-544517737?src=icrkoFbNKbgMIqobi3QSsA-1-9"
        // img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "shake.spear",
        img_url: "https://pixabay.com/go/?t=image-list-no_watermark2-shutterstock&id=561669976"
        // img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "jabberwocky",
        img_url: "https://pixabay.com/en/alice-in-wonderland-rabbit-297198/"
        // img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    // possible bonus content
    likes: {},
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
    reviewForm: ["Review body cannot be blank"]
  },
  session: {
    id: 25,
    username: "jabberwocky",
    img_url: "https://pixabay.com/en/dog-labrador-jolly-winks-view-2944964/"
    // img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```
