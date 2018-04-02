 {
        entities: {
            books: {
                1: {
                    id: 1,
                    title: Iron Gold,
                    author: Pierce Brown,
                    img_url: something.jpg,
                    platforms: ["PS4", "XB1", "PC"],
                    description: "They call him father, liberator, warlord, Reaper. But he feels a boy as he falls toward 
                      the pale blue planet, his armor red, his army vast, his heart heavy. It is the tenth year of war and 
                      the thirty-second of his life.",
                    publish_date: "January 16th 2018",
                    genres: ["Science Fiction", "Fantasy", "Fiction", "Science Fiction > Dystopia"]
                    status: "have read", 
                    review_ids: [1, 5, 420],
            },
            shelves: {
                1: {
                    id: 1,
                    title: "Favorites",
                    user: 1,
                    book_ids: [1, 2, 3, 4],
                }
            },
            reviews: {
                1: {
                    id: 1,
                    user_id: 1,
                    book_id: 1,
                    score: 3,
                    body: "this book is decent"
                }
            },
            users: {
            1: {
                id: 1.
                name: Pierce Brown,
                shelves: [420]
            }
        },
        ui: {
          loading: true/false
        }
        errors: {
            login: ["Incorrect username/password combination"],
            signup: ["Could not create account"],
            review: ["Review body cannot be blank"],
        },
        session: {
            id: 1,
            email: "bobbert@bobbert.com",
        }
    }