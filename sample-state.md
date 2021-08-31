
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
                duration: 10,
                elevation_change: 0,
                date: Sun, 08 Jan 2012 00:00:00 +0300
                distance: 2.1,
                created_at: Sun, 08 Jan 2012 03:00:00 +0300
                updated_at: Sun, 08 Jan 2012 03:00:00 +0300
            }
        
        }

        comments: {
            1: {
                id: 1,
                author_id: 2,
                list_id: 1,
                body: 'this is a sweet card'
            }
            2: {
                id: 2,
                author_id: 3,
                list_id: 3,
                body: 'i want this!'
            }
        }

        favorites: {
            1: {
                id: 1,
                user_id: 1,
                list_id: 3,
            }
        }
    }

    ui: {
        loading: true/false,
        modal: true/false
    }

    errors: {
        login: ["Incorrect username/password combination"],
        listForm: ["Body cannot be blank", "Title cannot be blank", "Price cannot be blank",
         "Body cannot be blank", "Color cannot be blank", "Condition cannot be blank",
         "Rarity cannot be blank", "Types cannot be blank"],
        comment: ["Comment cannot be blank"]
    }
} 