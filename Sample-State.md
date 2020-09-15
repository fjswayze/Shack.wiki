 ```
{
   entities: {
     messages: {
       1: {
         id: 1,
         body: "Found a great shack in Norway!",
         channelId: 5,
         directMessageId: [],
         userId: 11,
         parentMessageId: []
       }
     },
     users: {
       11: {
         id: 11,
         username: "Francis Swayze",
         email: "iloveshacks@gmail.com",
         channels: [5, 10, 13],  
         status: "",
         title: "",    `
       }
     },
     channels: {
       5: {
         id: 5,
         name: "Norwegian Shacks",
         description: "a channel for discussing the best shacks in Norway"
       }
     },
     directMessages: {
       10: {
         id: 10
       }
     },
     profilePictures: {
       46: {
         id: 46,
         url: "insert url here",
         user_id: 11
       }
     }
   },
   ui: {
     loading: true / false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     messageForm: ["Message body cannot be blank"],
   },
   session: { currentUserId: 11 }
 }

```