    {  
        session: {  
            currentUserId: 5
        },  
        ui: {  
            modal: "",
            task_form: {
                task_type_id: 5,
                step: 2,
                describe: {
                    interest: "browsing",
                    location: "",
                    size: "medium",
                    details: "We need a musician to perform at our annual block party fundraiser!"
                },
                select_artist: {
                    artist_id: 10
                },
                select_time: {
                     start_date: "",
                     end_date: ""
                }
            }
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
                5: {  
                    id: 5,  
                    first_name: "bobby",  
                    last_name: "tables",
                    email: "bob@tablo.co",  
                    profile_picture_url: "",  
                    reviews: []
                },  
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
        errors: {
            session: [],
            user: [],
            tasks: [],
            task_form: [],
        }
    }  