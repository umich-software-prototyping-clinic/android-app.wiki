#Adding Parse Analytics  
Add the following line to your MainActivity.java onCreate() method:  
`ParseAnalytics.trackAppOpenedInBackground(getIntent());`  

# Adding Google Analytics  

In order to add Google Analytics to your application, you must first verify a couple things:  
1. You have a google account, if not [create one here](https://accounts.google.com/SignUp?continue=https%3A%2F%2Fwww.google.com%2F&hl=en).  
2. In your cradle-wrapper.properties file your have the line:  
`distributionUrl=https\://services.gradle.org/distributions/gradle-2.10-all.zip`  
_If the number at the end of the line is different, you must change it to 2.10_  


Now follow the guide provided by Google here:
[Get Started With Google Analytics for Android](https://developers.google.com/analytics/devguides/collection/android/v4/)  

When **creating your configuration file** for use with the provided example application for this guide, then ensure your app name is **ExampleApp** and your package name is **com.parse.exampleapp**. Otherwise use the appropriate name and package for your application.  

**When adding code**, anywhere the guide provided by Google writes "AnalyticsApplication" it equates to "ExampleApp" for this guides app.  Additionally for logging when the screen changes, start by adding the code given in your `onCreate()` methods, bear in mind that the parameters for the first two lines of code are all string values you may set to whatever you desire.  

When you're all set following the Google guide, go to [analytics.google.com](https://www.analytics.google.com) to see the analytics on your application.  

##Adding User Tracking
In order to add user tracking you must use the parse object ids to uniquely identify logged in users.  

Assuming your google analytics tracker instance is called "mTracker". On a logged in user call the code:  
` mTracker.set("&uid",  currentUser.getObjectId() );`  
This will tell google analytics the specific objectID of the currently logged in user.  

In order to find these users type in the analytics search bar "User Explorer" and click to go to view all unique users.