Welcome to the gui wiki!

This page is to hammer out expectations for what names our api will use.

**Users**
* username
* password


**Activity**
* user = models.ForeignKey(User) (not needed in form; comes with logged in http request)
* full_description
* units


**Datapoint**
* user = models.ForeignKey(User)
* activity = models.ForeignKey(Activity)
* reps
* timestamp