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
       profileUrl: "#",
       age:'21',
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
       profileUrl: "#",
       age:'22',
       }          
     },
   },
   boards: {
     1: {
       id: 1, 
       name: "Travel", 
       description: "Places to go checklist",
       userId: 2,
      },
    },
    pins: {
      11: {
        id: 1, 
        title: "fun photos",
        description: "ideas inspiration",
        image_url: "#",
        userId: 1,
       },
      12: {
        id: 1, 
        title: "adventure",
        description: "make the impossible become possible",
        image_url: "#",
        userId: 2,
       },
    },
    follows: {
       31: {
        id: 31,
        followerId: 1,
        followableId: 2,
        followableType: "USER",
       },
       32: {
        id: 32,
        followerId: 2,
        followableId: 1,
        followableType: "BOARD",
       },
    },
    comments: {
        41: {
         id:41,
         userId: 1, 
         pinId: 11,
         content: "What a beautiful place!"
        },
        42: {
         id:42,
         userId: 2, 
         pinId: 12,
         content: "That's my dream place"
        },
    },
    ui: {
       loading: true/false,
       modal: null
    },
    errors: {
       session: ["Invalid username or password"],
       pinForm: ["Title cannot be blank"],
       boardForm: ["Title cannot be black"],
    },
    session: {
       currentUserId: 1
    },
  
 }
}
```


