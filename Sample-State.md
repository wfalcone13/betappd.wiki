# State Shape





      entities: {
      Beers: {
         1: { 
           id: 1
           name: 'Dales Pale Ale',
           style: 'Pale Ale',
           brewery_id: 1,
           abv: 6.5,
           ibu: 65,
           rating: 5,
           description: 'Beer description',
           checkin_id: [9,10,11]
         },
         2: { 
           id: 2
           name: 'Peroni Nastro Azzurro',
           style: 'Lager - Euro',
           brewery_id: 3,
           abv: 5.1,
           ibu: None,
           rating: 5,
           description: 'Beer description',
           checkin_id: [5,6,7,8]
         },
         3: { 
           id: 3
           name: 'Sierra Nevada',
           style: 'Pale Ale',
           brewery_id: 2,
           abv: 5.6,
           ibu: 38,
           rating: 5,
           description: 'Beer description',
           checkin_id: [1,2,3,4]

         }  
      },
      user: {
        5: {
         id: 5,
         name: 'william'
         res_ids: [122,123,124]
         sav_ids: [125,126,128]
        } 
      } 

      checkin/reviews: {
          1:{   
           id: 1,
           user_id: 5,
           restaurant_id: 3,
           body: 'this is a review!,
           stars: 4
         }
          2:{   
           id: 2,
           user_id: 5,
           restaurant_id: 2,
           body: 'this is a review!,
           stars: 4
         },
      Breweries: {

         },
     },

     ui: {

      loading: true/false

      },

     errors: {
      
       login: ["Incorrect username/password combination"],
       booking: ["Time does not exist", "Party size not available"]
     
      },

     
     session: {currentUserId: 5}



