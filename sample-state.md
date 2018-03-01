      
    {
      entities: {
        restaurants: {
          1: {
            id: 1,
            name: "pr&ince",
            reviews_count: 240,
            stars: 4.5,
            price_range: 2, // price would represent like $$
            category: [Thai, Asian Fusion],
            location: { 
                addr: 80 Wayne St, Jersey City, NJ 07302, 
                direction: link_url, 
                phone: 201-737-4911, 
                share: send_url
            } , //this should be data from google API 
            pictures: [xxxx1.jpg, xxx2.jpg], 
            reviews: {
              1: { id: 1, 
                   img_url: profile1.jpg, 
                   comment: "the protein choices range from prok belly to crab cake with sriracha mayo"
                  },
              2: { id: 2,
                   img_url: profile2.jpg
                 }, 
              3: { id: 3,
                   img_url: profile3.jpg
                  }
             },
             business_info: {
                operation_hours: {
                    mon: 11:30 - 11:00, 
                    tue: 11:30 - 11:00, 
                    wed: 11:30 - 11:00, 
                    thu: 11:30 - 11:00, 
                    fri: 11:30 - 11:00, 
                    sat: 11:30 - 11:00, 
                    sun: 11:30 - 11:00, 
                }, 
                menu: {
                  "porkbelly": 9, 
                  "curry chicken pad thai": 9                
                }
                more_info: {
                  "takes reservation": no, 
                  "delivery": no, 
                  "take-out": yes, 
                  "accepts credit cards": yes, 
                  "accepts applye pay": no
                }
             },
             new_review: {
                review: "",
                add_photo: "", 
                share: "", 
                bookmark: ""
              }
          },
        },
        users: {
          11: {
            id: 11,
            username: "blue_macaw",
            img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg", 
            friends: user_id, 
            reviews: 32, 
            bookmarks:  , 
            following:  , 
            followers: , 
            location: 
          }
          23: {
            id: 11,
            username: "blue_macaw",
            img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg", 
            friends: user_id, 
            reviews: 32, 
            bookmarks:  , 
            following:  , 
            followers: , 
            location: 
          },
          25: {
            id: 11,
            username: "blue_macaw",
            img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg", 
            friends: user_id, 
            reviews: 32, 
            bookmarks:  , 
            following:  , 
            followers: , 
            location: 
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
      },
      session: {
        id: 57,
        username: "blue_hawk",
        img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
      }
    }
