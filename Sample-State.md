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
         first_name: 'william',
         last_name:  'falcone',
         username: 'wjf0003',
         check_rev_ids: [122,123,124]
         comment_ids: [125,126,128],
         toast_ids: [300, 301, 333]
        } 
      } 

      checkin/reviews: {
          1:{   
           id: 1,
           author_id: 5,
           beer_id: 3,
           body: 'this is a review!,
           rating: 4,
           comment_ids: [125,127,129],
           toast_ids: [300]
         }
          2:{   
           id: 2,
           author_id: 3,
           beer_id: 1,
           body: 'this is a review!,
           rating: 3,
           comment_ids: [135,137,139],
           toast_ids: [320]
         }
        },
      Comments: {
           135:{
             id: 135,
             author_id: 5,
             review_id 2,
             body: 'this is a comment'
             } 
         },
      Toasts: {
            320:{
             author_id: 5,
             review_id: 2
             }
         }, 
      Breweries: {
           2:{   
             id: 2,
             name: 'Birra Peroni',
             address: 'Roma, Roma Italy',
             description: 'this is a description!
             }
         }
     },

     ui: {

      loading: true/false

      },

     errors: {
      
       login: ["Incorrect username/password combination"],
       beer: ["Beer Already exists"]
     
      },

     
     session: {currentUserId: 5}



