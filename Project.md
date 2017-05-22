### Description
My project is a Web application where people can write and search for movie reviews. this project allows admins and editors to provide editorial reviews for movies fans to read. Registered users can provide user reviews. Unregistered users can only view the reviews.

### Domain objects
1. Movies
1. Users 
1. Reviews
1. up votes and down votes

### Human Users
1. Movies fans
1. editors 
1. Content owners

### Goals
1. Movie fans:
 - A common platform to share their views
 - Find new movies 
 - connect and socialize with other movie fans

2. Editors
 - Platform to share their views
 - Connect with content owners and fans
 - earn revenue

3. Content owners 
 - get a platform to advertise Content
 - help to endorse other Editors
 - Connect with fans  
 - earn revenue

### Relationship 
### User to User
1. Movie fans
 - one fan can follow many editors and content owners
 - upvote/comment other users
2. Editors
 - Review other users content
 - endorse content owners
3. content owners 
 - Endorse Editors

### User to domain objects
1. Movie fans
 - follow Movies
 - fans can Write reviews 
2. Editors 
 - Reviews upcoming movies
 - follow other editors
 - follow content owners
3. Content Owners
 - Show Content
 - Advertise shows
 - endorse editors

### domain objects to domain objects
1. Movies
  - can be reviewed by many Editors
  - can be endorsed by many Users
2. Users 
  - users can follow Movies
  - users can follow other users
3. Reviews
  - can be upvoted/downvoted by other users
  - reviews can have comments