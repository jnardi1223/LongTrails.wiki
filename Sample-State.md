Sample State 
{
	entities: {
		users: {},
		posts: {}
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		postErrors: []
	}
}


{
{ entities: {...}, session: {...}, ...etc}
    entities: {
        users: {
            23: {
              	   id: 23,
                   firstname: “Jim“,
                   lastname: “Nardi“,
                   email: “jnardi1223@gmail.com",
            },
            18: {
                   id: 18,
                   firstname: “Justin“,
                   lastname: “Gray”,
                   email: “Justin@hiker.com"
            }, 
            27: {
                   id: 27,
                   firstname: “Brian“,
                   lastname: “Mahon“,
                   email: “Brian@hiker.com"
            }, 
	Trails: {
            1: {
                   id: 1,
                   trail_name: “Mirror Lake“,
                   summary: “Mirror Lake, Castle Craig, Merimere Reservoir Loop is a 4.4 mile heavily trafficked loop 
                   trail located near Meriden, Connecticut that features a lake and is rated as moderate. The trail 
                   is primarily used for hiking, running, nature trips, and bird watching and is best used from April until 
                   October. Dogs are also able to use this trail.”,
		   length: 4.6,                   
		   elevation_gain: 4.6, 
                   difficulty: “Moderate” 
                   parkId: 2
               },
            3: {
                  id: 3,
                  trail_name: “Bear Mountain Rd“,
                  summary: “Bear Mountain via Red, White, and Yellow Trails Loop is a 2.2 mile lightly trafficked loop trail located near 
                  Danbury, Connecticut that features beautiful wild flowers and is rated as moderate. The trail offers a number of activity 
                  options and is accessible year-round. Dogs are also able to use this trail but must be kept on leash.”,
	          length: “2.2 miles”,                   
		  elevation_gain: “344ft”, 
                  difficulty: “Moderate” 
                  parkId: 5
               },
            4: {
                 id: 3,
                 trail_name: “Bear Mountain Rd“,
                 summary: “Metacomet Trail: Southington Road to Woodford Avenue  is a 10.5 mile moderately trafficked point- 
                 to-point trail located near Berlin, Connecticut that features a lake and is rated as difficult. The 
                 trail is primarily used for hiking and nature trips and is best used from May until October. Dogs are also 
                 able to use this trail but must be kept on leash.”.
	         length: “10.5 miles”,                   
		 elevation_gain: “1,499ft”, 
                 difficulty: “Hard” 
                 parkId: 7
            }
}