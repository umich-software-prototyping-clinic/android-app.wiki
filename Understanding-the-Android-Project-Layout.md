# Understanding the Android Project Layout  

While there are many moving parts to an android project, many of them get set up with working default configurations by Android Studio automatically. However, the 3 main components that a beginning developer needs to know about are:  
1. Android Manifest File  
2. Java Class Files 
3. XML Layout Files  

## Android Manifest File  
In your project browser there is a folder named "manifests" which contains just one file, AndroidManifest.xml. The main purpose of this file for your purposes is to register your "Activities" or the specific pages that your android app will have (i.e. a home page, or a login page). This is done like so:

`<activity android:name="com.parse.exampleapp.Welcome" >  
        </activity>`  

Here, I'm telling the android compiler (the thing that makes your code all work together) that there will be a page called "Welcome" located in the subdirectory com.parse.exampleapp. This will be in your java folder in the project directory. You could have any number of registered activities for as many pages as you need, but they MUST be in there if its a viewable page.  

##Java Class Files  
In your project browser there is a folder named "java", and within that there should be a folder that follows the pattern your gave to uniquely name your project, in our example app that is com.parse.exampleapp. Within this folder you place all of the individual files defining any java code you want written. This primarily is going to start with code for your activities, but also could contain general code to help your application function (i.e. a file that has code to compute the ranking of a search query, then this code is called by one of your activities).  

##XML Layout Files  
In your project browser there is a folder named "res", and within that another one called "layout". This contains all of the designs for the pages (or screens) in your app. Very often you will have one layout per activity registered in your app. The layout files are what make your app look the way you want it, the java code just tells android how to use the elements you place in a layout file. Just by navigating through some of the files we provided you can start to get a feel for how layout files work. But if you need a specific element, just search it on the web, typically you can find what you're looking for.