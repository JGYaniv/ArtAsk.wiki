    {  
        session: {  
            currentUserId: 50  
        },  
        ui: {  
            progress_bar_step: 2,
            display_review_modal: false
        },  
        entities: {  
            task_type: {  
                2: {  
                    id: 2,  
                    title: "Music",  
                    details: "Write a song for our video."  
                }  
            },  
            users: {  
                10: {  
                    id: 10,  
                    first_name: "Rick",  
                    last_name: "Astley",  
                    profile_picture_url: "imgur.com/12351231.jpg",  
                    review: {  
                        5: {  
                            user_id: 23,  
                            message: "Rick rolled out an instant classic for our fundraising video!"  
                        }  
                    }  
                },  
                100: {  
                    id: 100,  
                    first_name: "Al",  
                    last_name: "Yankovic",  
                    profile_picture_url: "imgur.com/00032122.jpg",  
                    review: {  
                        30: {  
                            user_id: 135,  
                            message: "Al's Despacito parody was a hit with our constituency."  
                        }  
                }  
            }  
        },  
        form: {
          task_type_id: 2,
          description: "Write a song for our new CTA video!",
          account_type: "artist,
          artist_id: null, (will be filled once an artist is selected),
          start_date: 01/01/2021,
          end_date: 03/01/2021
        }
    }  