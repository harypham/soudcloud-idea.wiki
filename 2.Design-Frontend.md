## Design Frontend

### Root Hierarchy
- App
  - NavBar
  - Main
  - Footer
- TrackPlayer *can exist on any page* 

### Track Player 
  - Track Player Container + Track Player
    - Routes: all 
    - State: 
      - current track
        - for: id, image, title, user, song_url
![Trackplayer](https://github.com/harypham/soudcloud-idea/blob/master/images/trackplayer.png?raw=true)
### App 
### NavBar
- NavBarContainer + NavBarComponent 
  - Routes: all 
  - State: 
    - currentUser *null or true*  
### Main 
### Session 
- SessionFormContainer + Session Form 
  - Routes: 
    - /signup
    - /login
  - State:
    - errors 
    - input state (pre-filled values stay if unsuccessful submit) 

![SessionForm](https://github.com/harypham/soudcloud-idea/blob/master/images/SessionFrom.png?raw=true)
### Tracks
  - TrackIndexContainer + TrackIndex 
    - Routes: 
      - /tracks
      - /user/:user_id
    - State: 
      - tracks
      - users
![TrackIndex](https://github.com/harypham/soudcloud-idea/blob/master/images/trackIndex.png?raw=true)
  - TrackShowContainer + TrackShow 
    - Routes: 
      - /tracks/:track_id
    - State: 
      - tracks
      - user
    - Nested Containers:
      - CommentFromContainer + Comment Form
      - CommentIndexContainer + CommentIndex 
        - State: 
          - comments 
            - *has user data*
![TrackShow](https://github.com/harypham/soudcloud-idea/blob/master/images/TrackShow.png?raw=true)
  - TrackFormContainer + TrackForm 
    - Routes: 
      - /tracks/new 
      - /tracks/:track_id/edit
    - State: 
      - tracks
        - *if editing needs prefill* 
![TrackForm](https://github.com/harypham/soudcloud-idea/blob/master/images/trackFrom.png?raw=true)
### Users
  - UserShowContainer + UserShow 
    - Routes: 
      - /users/:user_id
    - State: 
      - users
      - tracks 
    - Nested Componenets:
      - TrackIndexContainer + TrackIndex 
        - *filtered to only show user's uplaoded tracks*
![UserShow](https://github.com/harypham/soudcloud-idea/blob/master/images/usershow.png?raw=true)
### Footer 
  - FooterContainer + Footer
    - Rotues: all 
    - State: none 