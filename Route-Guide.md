          

###User Facing Data

***
#####Countdowns
     api/countdowns 
         example output: [{"end":"2016-10-11 12:12:12","label":"First Countdown","start":"2016-10-10 12:12:12"},{"end":"2016-10-11 12:12:12","label":"Second Countdown","start":"2016-10-10 12:12:12"}]

     api/countdowns/{label}
         example output: {"end":"2016-10-11 12:12:12","label":"First Countdown","start":"2016-10-10 12:12:12"}
  
#####Schedule
     api/schedule
         example output: [{"name":"Food","time":"2016-12-11 12:12:12","location":"2nd Floor"},{"name":"More Food","time":"2016-12-12 12:12:12","location":"2nd Floor"}]

     api/schedule/{name}
         example output: {"name":"Food","time":"2016-12-11 12:12:12","location":"2nd Floor"}

#####Announcements
     api/announcements
         example output: [{"date":"2016-12-11 12:12:12","title":"SuchAnnounce","content":"muchcontents"},{"date":"2016-11-11 12:12:12","title":"SuchAnnounce2","content":"muchcontents2"}]

     api/announcements/{title}
         example output: {"date":"2016-12-11 12:12:12","title":"SuchAnnounce","content":"muchcontents"}
  
#####Maps
     api/maps
         example output: [{"label":"thebestmap","order":0,"mapURL":"http://www.suchurl.com"},{"label":"theworstap","order":1,"mapURL":"http://www.suchurl2.com"}]

     api/maps/{label}
         example output: {"label":"thebestmap","order":0,"mapURL":"http://www.suchurl.com"}

#####Sponsors
     api/sponsors
         example output: [{"name":"Bluebell Icecream","order":0,"imgURL":"http://yep.com/img"},{"name":"Barbell Brigade","order":1,"mapURL":"http://bb.com/img"}]

     api/sponsors/{name}
         example output: {"name":"Bluebell Icecream","order":0,"imgURL":"http://yep.com/img"}


###Users Data

***
     api/users/{username} 
         example output: 


