This tutorial will teach you to add a button to an android app. 

This tutorial assumes that you have familiarized yourself with the concepts in the Introduction. already have an activity in the project and you are using an XML layout.

**1. Creating a simple layout**

We need to open the file titled project/res/layout/main.xml and change it to the following:

	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
	    android:orientation="vertical"
    	android:layout_width="fill_parent"
    	android:layout_height="fill_parent"
    	>
	<TextView 
	    android:layout_width="fill_parent"
	    android:layout_height="wrap_content"
	    android:text="This is a simple two button app. \r\n \r\n Tell your user what your app does 			here \r\n \r\n \r\n \r\n"
	    android:padding="10dp"
	    android:textColor="#FFFFFF"
	    />
	<Button
	 android:id="@+id/buttonStart"
 	android:layout_width="fill_parent"
	 android:layout_height="wrap_content"
	 android:text="Start"/>
	<Button
	 android:id="@+id/buttonStop"
	 android:layout_width="fill_parent"
	 android:layout_height="wrap_content"
	 android:text="Stop"/>
	</LinearLayout>

We also need to change our AndroidManifest.xml file to the following:

     <?xml version="1.0" encoding="utf-8"?>
     <manifest xmlns:android="http://schemas.android.com/apk/res/android"
          package="com.idleworx.android.twobuttonapp"
           android:versionCode="1"
                android:versionName="1.0">
        <uses-sdk android:minSdkVersion="8" />
 
             <application android:icon="@drawable/icon" android:label="@string/app_name">
             <activity android:name=".TwoButtonApp"
                         android:label="@string/app_name">
               <intent-filter>
                  <action android:name="android.intent.action.MAIN" />
                   <category android:name="android.intent.category.LAUNCHER" />
               </intent-filter>
             </activity>
   
            </application>
          </manifest>

We should next run this code in an emulator to produce the following result:

![](http://i.imgur.com/leLFNE3.png)


We can the layout XML and add the button element.  Assign an ID with the “@+id” operator.  The + tells Android to generate an ID for this element so that you can reference it in your Java files.

This is an example. Your layout and text elements will probably be very different. In this example case, the ID of the button is “close”.

<Button android:id="@+id/close"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"
    android:text="@string/title_close" />

Open the activity class.  Add a class property to hold a reference to the button.

The code follows below:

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