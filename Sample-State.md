```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'shawna',
        email: 'shawna@gmail.com'
      },
      2: {
        id: 2,
        username: 'alex',
        email: 'alex@gmail.com'
      },
      3: {
        id: 3, 
        username: 'michael',
        email: 'michael@gmail.com'
      }
    },
    listings: {
      1: {
        id: 1,
        title: 'Floral Suite at Ardrhu House',
        lister_id: 1,
        description: 'Private room in a castle hosted by Shawna',
        address: '123 Main Dr. Onich, Scotland, United Kingdom',
        longitude: '-5.2243 W',
        latitude: '56.7029 N'
      },
      2: {
        id: 2,
        title: 'Castle Cottage overlooking Lake George',
        lister_id: 3,
        description: 'Castle hosted by Michael',
        address: '456 Second Ave. Bolton, New York, United States',
        longitude: '-73.6551 W',
        latitude: '43.5571 N'
      }
    },
    images: {
      1: {
        id: 1, 
        url: 'ex1.img',
        listing_id: 1
      },
      2: {
        id: 2, 
        url: 'ex2.img',
        listing_id: 1
      },
      3: {
        id: 3, 
        url: 'ex3.img',
        listing_id: 2
      },
      4: {
        id: 4, 
        url: 'ex4.img',
        listing_id: 2
      }
    },
    reservations: {
      1: {
        id: 1,
        listing_id: 1,
        user_id: 1,
        start_date: '4/5/2022',
        end_date: '4/16/2022'
      },
      2: {
        id: 2,
        listing_id: 2,
        user_id: 3,
        start_date: '12/28/2022',
        end_date: '1/5/2023'
      },
      3: {
        id: 3,
        listing_id: 2,
        user_id: 1,
        start_date: 4/10/2023,
        end_date: 4/25/2023
      }
    },
    reviews: {
      1: {
        id: 1, 
        listing_id: 1, 
        user_id: 1,
        rating: 4,
        body: 'great stay, wonderful location, no issues and good communication from owner',
      },
      2: {
        id: 2,
        listing_id: 2, 
        user_id: 3,
        rating: 2,
        body: 'it was very cold and not much to do in bolton for New Years Eve'
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listingForm: ["Listing title and/or description cannot be blank"],
    reviewForm: ["Review rating and/or body cannot be blank"],
  },
  session: { currentUserID: 1 }
}

```