# Sample State

 
    {
    entities:
	        {
            users: {
		            1: {
		                id: 1
		                username: chrisvidic
		                email: chrisemail@gmail.com
		            }
		            2: {
		                id: 2
		                username: alsochrisvidic
		                email: chrissecondemail@gmail.com
		            }
		    }

	        workouts: {
		            1: {
		                id: 1,
		                user_id: 1,
		                route_id: 1,
		                workout_type: 'run',
		                title: 'Run in rain',
		                description: 'Fun run in rain'
		                duration: 21,
		                elevation_change: 105,
		                date: Sun, 01 Jan 2012 00:00:00 +0300
		                distance: 2.1,
		                created_at: Sun, 01 Jan 2012 03:00:00 +0300
		                updated_at: Mon, 02 Jan 2012 03:00:00 +0300
		            }

		            2: {
		                id: 2,
		                user_id: 1,
		                route_id: 2,
		                workout_type: 'swim',
		                title: 'quick swim',
		                description: 'short swim'
		                duration: 10,
		                elevation_change: 0,
		                date: Sun, 08 Jan 2012 00:00:00 +0300
		                distance: 2.1,
		                created_at: Sun, 08 Jan 2012 03:00:00 +0300
		                updated_at: Sun, 08 Jan 2012 03:00:00 +0300
		            }
			}

	        routes: {
	            1: {
	                id: 1,
	                user_id: 2,
		            location_data: [[40.7812, -73.9665][40.7812,-74.9665]...],
		            title: 'Run around park'
	            }
	            2: {
	                id: 2,
	                author_id: 2,
	                location_data: [[40.7812, -73.9665][40.7812, -73.9655],
	                title: 'Swim in lake'
	            }
        }
    }

    ui: {
        loading: true/false,
        modal: true/false
    }

    errors: {
        login: ["Incorrect username/password combination"],
        workoutForm: ["Description cannot be blank", "Title cannot be blank", "Workout type cannot be blank", "Route cannot be blank"],
        routeForm: ["Title cannot be blank", "Need location data"]
    }
    }
	 