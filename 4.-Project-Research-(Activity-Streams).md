## What is Activity Streams?

**Activity Streams** is a way to generate and display actions based on the activity of a website. One can get specific user actions based on custom definitions. These actions then saved into the database and can be displayed to users afterward. Let's think about a photo-sharing website. One can upload a photo. After this activity can be saved to a database. And we can display this activity to users who are friends of the user who uploaded the photo.

***

## Components of Activity Streams

**Activity Streams** has four main components. Below I tried to explain them.

1. **Actor:** Defines who took the action. An activity **must** always have this object.  
2. **Verb:** Defines what action was taken. An activity **must** always have this object.  
3. **Object:** Defines on which the action was taken. This is an **optional** field.  
4. **Target:** Defines to which the action was taken. This is an **optional** field.  

Let's consider the example we have given above and define the components.

<pre>
Mine<b>(Actor)</b> uploaded<b>(Verb)</b> a new photo<b>(Object)</b> to her space<b>(Target)</b>.
</pre>

Let's see an example in JSON format. Expresses the statement 'http://www.test.example/martin' created 'http://example.org/foo.jpg'. No additional detail is given.

This example directly was taken from [https://www.w3.org/TR/activitystreams-core/#example-1](https://www.w3.org/TR/activitystreams-core/#example-1). Please visit here for more details.

```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Martin created an image",
  "type": "Create",
  "actor": "http://www.test.example/martin",
  "object": "http://example.org/foo.jpg"
}
```