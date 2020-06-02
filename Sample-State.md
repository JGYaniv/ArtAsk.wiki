    {  
        session: {  
            currentUser: {
                id: 5,
                email: "bob@tablo.co",
                first_name: "bobby",
                last_name: "tables",
             }  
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
            tasks: {
                100: {  
                    title: "Mural",  
                    details: "We need a mural painter for our new community center in Brooklyn.",
                    artist_id: 10,
                    task_type_id: 5,
                },
                100: {  
                    title: "Writer",  
                    details: "Need a writer to help with our website's mission statement.",
                    artist_id: 120,
                    task_type_id: 10,
                },
            },  
            reviews: {
                5: {  
                    user_id: 23,  
                    message: "Rick rolled out an instant classic for our fundraising video!"  
                },
                30: {  
                    user_id: 135,  
                    message: "Al's Despacito parody was a hit with our constituency."   
                },
            },
            users: {  
                10: {  
                    id: 10,  
                    first_name: "Rick",  
                    last_name: "Astley",  
                    profile_picture_url: "imgur.com/12351231.jpg",  
                    reviews: [5]
                },  
                100: {  
                    id: 100,  
                    first_name: "Al",  
                    last_name: "Yankovic",  
                    profile_picture_url: "imgur.com/00032122.jpg",  
                    reviews: [30] 
                }  
            }  
        },  
        form: {
          task_type_id: 2,
          title: "New Jingle",
          details: "Write a song for our new CTA video!",
          artist_id: 5,
          start_date: 01/01/2021,
          end_date: 03/01/2021
        }
    }  