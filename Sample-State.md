``` js
{
 entities: {
    users: {
     1: {
       id: 1,
       username: "summer_time",
       firstName: "Ava",
       lastName: "Kuan",
       location: "Seattle, WA",
       email: "summer@gmail.com",
       description: "Keep your passion up", 
       boardIds: [1], 
       pinIds: [11,12],  
       follows: {
         followers: [2, 5],
         followings: [1, 6],
       } 
     },
     2: {
       id: 2,
       username: "icecream",
       firstName: "Jacky",
       lastName: "Hong",
       location: "Orlando, FL",
       email: "icecream@gmail.com",
       description: "Everyday is a good day", 
       boardIds: [1],
       pinIds: [1,4],  
       follows: {
         followers: [1, 7],
         followings: [1, 5],
       }          
     },
   },
   boards: {
     1: {
       id: 1, 
       name: "Travel", 
       description: "Places to go checklist",
       userId: 2,
       followerIds: [1],
       pinIds: [2],
      },
    },
    pins: {
      11: {
        id: 1, 
        title: "fun photos",
        description: "ideas inspiration",
        link: "#",
        userId: 1,
       },
      12: {
        id: 1, 
        title: "adventure",
        description: "make the impossible become possible",
        link: "#",
        userId: 2,
       },
    },
    follows: {
       31: {
        id: 31,
        followerId: 1,
        followableId: 2,
        followableType: "user",
       },
       32: {
        id: 32,
        followerId: 2,
        followableId: 1,
        followableType: "board",
       },
    },
    ui: {
       loading: true/false
    },
    errors: {
       login: ["Invalid username or password"],
       pinForm: ["Title cannot be blank"],
    },
    session: {
       currentUserId: 1
    },
  
 }
}
```


