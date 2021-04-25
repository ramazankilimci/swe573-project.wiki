## What is Activity Streams?

**Activity Streams** is a way to generate and display actions based on the activity of a website. One can get specific user actions based on custom definitions. These actions then saved into the database and can be displayed to users afterward. Let's think about a photo-sharing website. One can upload a photo. After this activity can be saved to a database. And we can display this activity to users who are friends of the user who uploaded the photo.

***

## Components of Activity Streams

**Activity Streams** has four main components. Below I tried to explain them.

**Actor:** Defines who took the action. An activity **must** always have this object.  
**Verb:** Defines what action was taken. An activity **must** always have this object.  
**Object:** Defines on which the action was taken. This is an **optional** field.  
**Target:**
