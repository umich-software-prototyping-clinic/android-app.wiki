## This is a the wiki to assist in the development of web applications

**Development Tools**

A) **Android Studio**

Android Studio is the IDE that we will use to develop our Android applications

In order to download this IDE, please go to https://developer.android.com/develop/index.html and click the link to download the program

Click "install" and follow the basic install instructions

B) **Parse Backend Services**

Parse provides a database that holds data in the form of rows and columns. Each of the columns has a specific attribute like employee, salary and joining date (all of which are correlated to one another).

We suggest using Parse as the backend database for our application

c) **Git and Github for version control**

Git is a version control system; we can think of it as a series of snapshots of your code. You see a path of these snapshots, in which order they where created. You can make branches to experiment and come back to snapshots you took.

Git has a lot of documentation online so please review it as well if possible. Knowing git will help you a lot. 
GitHub, is a web-site on which you can publish your Git repositories and collaborate with other people.

You can learn more about Git, Github and download Github for Desktop from its offical website: github.com

**Instructions to name, clone, and open an Android application**

1.	**Open Android Studio**

2.	**Click create a new project**; upon creating the project it will ask you a name for the project

3.	To **upload the files from the project** into Version Control we can click either import into CVS or Create Git Repository
 
4.	To **clone a project**, we would need to start a new version of Android Studio. Upon restarting Android Studio, we would need to click **import from VCS**

5.	Upon entering credentials, we will be able to click the button called **clone the project** into Android Studio

6.	To open a new project on local machine we would need to restart Android Studio. We will need to click on **open a project** which will allow you to specify which project to open in Android Studio

**Tutorial to add button to project for Android**

This tutorial assumes that you already have an activity in the project and you are using an XML layout.

Open the layout XML and add the button element.  Assign an ID with the “@+id” operator.  The + tells Android to generate an ID for this element so that you can reference it in your Java files.

This is an example. Your layout and text elements will probably be very different. In this example case, the ID of the button is “close”.

<Button android:id="@+id/close"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"
    android:text="@string/title_close" />

Open the activity class.  Add a class property to hold a reference to the button.

Code block:
	   
private Button closeButton;
If you haven’t already, override the onCreate method.
Code block	   
@Override
protected void onCreate(Bundle savedInstanceState) {
}
For this example, we don’t need the saved instance state, so ignore it.
Now, in the onCreate method, attach a listener to the click event for the button.  This example will call “finish()” on the activity, the Android analog of clicking the close button on a window.
Code block	   
protected void onCreate(Bundle savedInstanceState) {
  this.setContentView(R.layout.layoutxml);
  this.closeButton = (Button)this.findViewById(R.id.close);
  this.closeButton.setOnClickListener(new OnClickListener() {
    @Override
    public void onClick(View v) {
      finish();
    }
  });
}

Here’s a short description of what’s happening. We first, get the button ID.  The ID created earlier in the layout, “close”, is compiled by Android and assigned a unique integer ID which is available to the application through the “R” class, which I assume is short for “Resources”.

Request a reference to the button from the activity by calling “findViewById”.  The button has to be retrieved from the activity because while an ID is unique in an activity, it is not unique among all activities.

Assign the retrieved button to an instance variable so that if you need it later, you can easily find it without having to query for it again.

Create a class implementing “OnClickListener” and set it as the on click listener for the button.
