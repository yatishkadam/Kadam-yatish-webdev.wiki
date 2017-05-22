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
### Movie fans:
1. A common platform to share their views
1. Find new movies 
1. connect and socialize with other movie fans

### Editors
1. Platform to share their views
1. Connect with content owners and fans
1. earn revenue

### Content owners 
1. get a platform to advertise Content
1. help to endorse other Editors
1. Connect with fans  
1. earn revenue

### Relationship 
### User to User
### Movie fans
1. one fan can follow many editors and content owners
1. upvote/comment other users
### Editors
1. Review other users content
1. endorse content owners
### content owners 
1. Endorse Editors

### User to domain objects
### Movie fans
1. follow Movies
1. fans can Write reviews 
### Editors 
1. Reviews upcoming movies
1. follow other editors
1. follow content owners
### Content Owners
1. Show Content
1. Advertise shows
1. endorse editors

### domain objects to domain objects
### Movies
1. can be reviewed by many Editors
1. can be endorsed by many Users
### Users 
1. users can follow Movies
1. users can follow other users
### Reviews
1. can be upvoted/downvoted by other users
1. reviews can have comments