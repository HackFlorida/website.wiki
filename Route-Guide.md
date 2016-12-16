           
###User Facing Data
***
####Countdowns
* api/countdowns    
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json 
[{"end":"2016-10-11 12:12:12","label":"First Countdown","start":"2016-10-10 12:12:12"},{"end":"2016-10-11 12:12:12","label":"Second Countdown","start":"2016-10-10 12:12:12"}] 
```
* api/countdowns/{label}  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
{"end":"2016-10-11 12:12:12","label":"First Countdown","start":"2016-10-10 12:12:12"}
```
####Schedule
* api/schedule  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
[{"name":"Food","time":"2016-12-11 12:12:12","location":"2nd Floor"},{"name":"More Food","time":"2016-12-12 12:12:12","location":"2nd Floor"}]
```
* api/schedule/{name}  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
{"name":"Food","time":"2016-12-11 12:12:12","location":"2nd Floor"}
```

####Announcements
* api/announcements  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
[{"date":"2016-12-11 12:12:12","title":"SuchAnnounce","content":"muchcontents"},{"date":"2016-11-11 12:12:12","title":"SuchAnnounce2","content":"muchcontents2"}]
```
* api/announcements/{title}  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
{"date":"2016-12-11 12:12:12","title":"SuchAnnounce","content":"muchcontents"}
```  
####Maps
* api/maps  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
[{"label":"thebestmap","order":0,"mapURL":"http://www.suchurl.com"},{"label":"theworstap","order":1,"mapURL":"http://www.suchurl2.com"}]
```
* api/maps/{label}  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
{"label":"thebestmap","order":0,"mapURL":"http://www.suchurl.com"}
```
####Sponsors
* api/sponsors  
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
[{"name":"Bluebell Icecream","order":0,"imgURL":"http://yep.com/img"},{"name":"Barbell Brigade","order":1,"mapURL":"http://bb.com/img"}]
```
* api/sponsors/{name}   
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
{"name":"Bluebell Icecream","order":0,"imgURL":"http://yep.com/img"}
```
***

###Users Data

The users table consists of four columns: **username**, **password**, **role** and **data**.
   
The role field can be one of the following ['**hacker**','**volunteer**','**mentor**','**sponsor**','**organizer**']
   
The data field stores a JSON object with the information about that user. This is what will be returned to the client upon making a GET request. Here are examples of the JSON objects for all types of users.

    hacker => {"bus":true,"name":"Juan Alfaro","email":"jfa13b@my.fsu.edu","major":"Computer Science","gender":"male","github":"https://www.github.com","rLunch":true,"rShirt":true,"resume":"https://drive.google.com","school":"Harvard Univerty","rDinner":true,"website":"https://www.google.com","birthday":"1995/18/1","linkedin":"https://www.linkedin.com/","rSticker":true,"wifiPass":"password","ethnicity":"white","dietaryRes":"vegetarian","rBreakfast":true,"schoolClass":"What","studentOrgs":["ACM","SHPE"]}

    volunteer => {"name":"John Dongy","rLunch":true,"rShirt":true,"school":"Florida State University","rDinner":true,"rBreakfast":true}

    mentor => {"name":"John Dengy","rLunch":true,"rShirt":true,"skills":["C++","MySQL","Flask"],"company":"Adobe","rDinner":true,"wifiPass":"password","rBreakfast":true}

    sponsor => {"name":"John Lee","rLunch":true,"rShirt":true,"company":"IBM","rDinner":true,"wifiPass":"password","rBreakfast":true}

    organizer => {"name":"John Organo","duties":["clean it all","walk the dog"],"rLunch":true,"rShirt":true,"rDinner":true,"rBreakfast":true}

There are currently 5 users in the database. Here are their usernames. ALL THE PASSWORDS ARE "password":

    juanfalfaro
    johnvolun
    johnmentor
    johnspons
    johnorga

Here are the routes:
***
* api/users/{username}   
&nbsp;&nbsp;&nbsp;&nbsp;example output: 
```json
{"bus":true,"name":"Juan Alfaro","email":"jfa13b@my.fsu.edu","major":"Computer Science","gender":"male","github":"https://www.github.com","rLunch":true,"rShirt":true,"resume":"https://drive.google.com","school":"Harvard Univerty","rDinner":true,"website":"https://www.google.com","birthday":"1995/18/1","linkedin":"https://www.linkedin.com/","rSticker":true,"wifiPass":"password","ethnicity":"white","dietaryRes":"vegetarian","rBreakfast":true,"schoolClass":"What","studentOrgs":["ACM","SHPE"]}
```

