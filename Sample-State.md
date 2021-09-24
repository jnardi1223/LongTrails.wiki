Sample State 
```js
{
  entities: {
         users: {
               23:{
              	   id: 17,
                   firstName: “Jim“,
                   lastName: "Nardi",
                   email: "jnardi1223@gmail.com"
                  },
               18:{
                   id: 18,
                   firstName: "Justin",
                   lastName: "Gray",
                   email: "Justin@hiker.com",
                  }, 
               27:{
                   id: 27,
                   firstName: "Brian",
                   lastName: "Mahon",
                   email: "Brian@hiker.com"
                  }
               }, 
       Trails: {
                1:{
                   id: 1,
                   trailName: "Mirror Lake",
                   summary: "Mirror Lake, Castle Craig, Merimere Reservoir Loop is a 4.4 mile heavily trafficked loop 
                   trail located near Meriden, Connecticut that features a lake and is rated as moderate. The trail 
                   is primarily used for hiking, running, nature trips, and bird watching and is best used from April until 
                   October. Dogs are also able to use this trail.",
		   length: 4.6,                   
		   elevationGain: 4.6, 
                   difficulty: "Moderate",
                   parkId: 2
                 },
               3:{
                  id: 3,
                  trailName: "Bear Mountain Rd",
                  summary: "Bear Mountain via Red, White, and Yellow Trails Loop is a 2.2 mile lightly trafficked loop trail located near 
                  Danbury, Connecticut that features beautiful wild flowers and is rated as moderate. The trail offers a number of activity 
                  options and is accessible year-round. Dogs are also able to use this trail but must be kept on leash.",
	          length: "2.2 miles",                   
		  elevationGain: "344ft", 
                  difficulty: "Moderate", 
                  parkId: 5
                 },
              4:{
                 id: 3,
                 trailName: "Bear Mountain Rd",
                 summary: "Metacomet Trail: Southington Road to Woodford Avenue is a 10.5 mile moderately trafficked point- 
                 to-point trail located near Berlin, Connecticut that features a lake and is rated as difficult. The 
                 trail is primarily used for hiking and nature trips and is best used from May until October. Dogs are also 
                 able to use this trail but must be kept on leash.".
	         length: "10.5 miles",                   
		 elevation_gain: "1,499ft", 
                 difficulty: "Hard", 
                 parkId: 7
                }
             },
      parks: {
             2:{
                id: 2,
                name: "Hubbard Park",
	        state: Connecticut, 
		town: Meriden,
                description: "Looking for a great trail in Hubbard Park, Connecticut? AllTrails has 8 great hiking trails, forest trails, 
                views trails and more, with hand-curated trail maps and driving directions as well as detailed reviews and photos from 
                hikers, campers, and nature lovers like you. Ready for some activity? There are 7 moderate trails in Hubbard Park ranging 
                from 3.3 to 6.7 miles and from 272 to 1,020 feet above sea level. Start checking them out and you'll be out on the trail in 
                no time!",
                parkType: "Town",
		highestElevation: 15,
               },
            8: {
                id: 8,
                name: "Bear Mountain State Park",
	        state: "New York", 
		Town: "Rockland",  
                description: "Looking for a great trail in Bear Mountain State Park, New York? AllTrails has 34 great hiking 
                trails, trail running trails, forest trails and more, with hand-curated trail maps and driving directions as well 
                as detailed reviews and photos from hikers, campers, and nature lovers like you. Ready for some 
                activity? There are 20 moderate trails in Bear Mountain State Park ranging from 0.6 to 7.8 miles and from 
                3 to 1,299 feet above sea level. Start checking them out and you'll be out on the trail in no time!",
                parkType: "State",
	        highestElevation: null
               }
            },
   reviews: {
             4:{
                id: 4,
                rating: 5,
                activityDate: "2021-07-16",
                reviewText: "Great hike, gets step towards the top but worth the view",
                userId: 16,
                hikeId: 4,
               },
            17:{
                id: 17 ,
                rating: 2,
                activityDate: "2020-5-01",
                reviewText: "Lots of loose rocks near the summit, not suitable for dogs or children",
                userId: 28,
                hikeId: 6,
               }
            }, 
    photos: {
             7:{
                id: 7,
                photoDate: "2020-07-16",
                caption: "View of central Connecticut form the top of Castle Craig!",
                userId: 19,
                hikeId: 4,
               }
             }
       },
   ui: {
        loading: false
       },
       session: {
        currentUser: 22
       },
       errors: {
        login: ["Invalid username or password. Please try again"]
      },

}
```