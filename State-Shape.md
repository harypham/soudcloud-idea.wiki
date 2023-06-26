
# Sound Cloud Clone
## State 
```javascript
 {
    entities: {
        users: {
            1: {
                id: 1,
                username: "username",
                email: "email",
                imgUrl: "img_url"
                trackList: [1,2,3,4]
            }
            ...
        },
        tracks: {
            1: {
                id: 1,
                title: "song title",
                description: "description",
                imgUrl: "img_url",
                trackUrl: "song url",
                uploaderId: 1,
                commentIds: [1,2,3],
                numLikes: 123,
                isLiked: false
            },
            ...
        },

        comments: {
            1: {
                id: 1,
                body: "comment copy",
                userId: 1
                trackId: 1,
            },
            ...
        },
    
    ui: {
       loading: true/false 
    },
    errors: {
       login: ["incorrect username/password combination"],
       signup: ["incorrect username/password input for new"],
       trackForm: ["sound url cannot be blank"] 
    },
    session: {
       current_user:{
            id: 57,
            username: 'username',
            imgUrl: 'img.png'
       }
    }
}
```