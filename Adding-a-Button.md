This tutorial will teach you to add a button to an android app. 

This tutorial assumes that you have familiarized yourself with the concepts in the Introduction. already have an activity in the project and you are using an XML layout.

**1. Creating a simple layout to produce a visual button**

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

**2.Adding on click code to make the buttons useful**

Please change the main java file for the program to the following:

	package com.idleworx.android.twobuttonapp;
	 
	import android.app.Activity;
	import android.os.Bundle;
	import android.util.Log;
	import android.view.View;
	import android.view.View.OnClickListener;
	import android.widget.Button;
	import android.widget.Toast;
	 
	public class TwoButtonApp extends Activity {
		 
	 private static String logtag = "TwoButtonApp";//for use as the tag when logging 
	   
	 /** Called when the activity is first created. */
		@Override
		public void onCreate(Bundle savedInstanceState) {
			super.onCreate(savedInstanceState);
			setContentView(R.layout.main);
			 
			Button buttonStart = (Button)findViewById(R.id.buttonStart);        
		 buttonStart.setOnClickListener(startListener); // Register the onClick listener with the implementation above
		   
		 Button buttonStop = (Button)findViewById(R.id.buttonStop);        
		 buttonStop.setOnClickListener(stopListener); // Register the onClick listener with the implementation above
		}
		 
		//Create an anonymous implementation of OnClickListener
		private OnClickListener startListener = new OnClickListener() {
			public void onClick(View v) {
			  Log.d(logtag,"onClick() called - start button");              
			  Toast.makeText(TwoButtonApp.this, "The Start button was clicked.", Toast.LENGTH_LONG).show();
			  Log.d(logtag,"onClick() ended - start button");
			}
		};
		 
		// Create an anonymous implementation of OnClickListener
		private OnClickListener stopListener = new OnClickListener() {
			public void onClick(View v) {
			 Log.d(logtag,"onClick() called - stop button"); 
			 Toast.makeText(TwoButtonApp.this, "The Stop button was clicked.", Toast.LENGTH_LONG).show();
			  Log.d(logtag,"onClick() ended - stop button");
			} 
		};
		 
		 
		@Override
	 protected void onStart() {//activity is started and visible to the user
	  Log.d(logtag,"onStart() called");
	  super.onStart();  
	 }
	 @Override
	 protected void onResume() {//activity was resumed and is visible again
	  Log.d(logtag,"onResume() called");
	  super.onResume();
	   
	 }
	 @Override
	 protected void onPause() { //device goes to sleep or another activity appears
	  Log.d(logtag,"onPause() called");//another activity is currently running (or user has pressed Home)
	  super.onPause();
	   
	 }
	 @Override
	 protected void onStop() { //the activity is not visible anymore
	  Log.d(logtag,"onStop() called");
	  super.onStop();
	   
	 }
	 @Override
	 protected void onDestroy() {//android has killed this activity
	   Log.d(logtag,"onDestroy() called");
	   super.onDestroy();
	 }
	}

This will cause the program to execute actions on clicking and will thereby add functional buttons to the app.

**Try It Yourself**

A. We can try to change the button so that it changes color when pressed 

To do this we need to first open the file titled project/res/layout/main.xml and change the lines:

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

to the following:

<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_pressed="true"
          android:drawable="@android:color/black" /> <!-- pressed -->
    <item android:drawable="@android:color/white" /> <!-- default -->
</selector>

This will change the two buttons in our example app to a button which changes color when pressed.

B. We can also change create a button which changes text when pressed

To make the button text changeable when clicked we can add a on-click listener to the main java file;  we need to add the following code in order to be able to make it function properly.

Button b = (Button) findViewById(R.id.button);

b.setOnClickListener(new OnClickListener() {
   @Override
   public void onClick(View v) {
       TextView tx = (TextView) findViewById(R.id.textView1);
       tx.setText("yourtext");
   }
});

C. We can also create a Radio Button which changes screen elements when pressed

In order to create a radio button which can be pressed we need to add the following code to project/res/layout/main.xml:
 
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:orientation="vertical" >

    <RadioGroup
        android:id="@+id/radioSex"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" >

        <RadioButton
            android:id="@+id/radioMale"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/radio_male" 
            android:checked="true" />

        <RadioButton
            android:id="@+id/radioFemale"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/radio_female" />

    </RadioGroup>

    <Button
        android:id="@+id/btnDisplay"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/btn_display" />

</LinearLayout>

We also need to add the following code to the main java file:

package com.mkyong.android;

import android.app.Activity;
import android.os.Bundle;
import android.view.View;
import android.view.View.OnClickListener;
import android.widget.Button;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.Toast;

public class MyAndroidAppActivity extends Activity {

  private RadioGroup radioSexGroup;
  private RadioButton radioSexButton;
  private Button btnDisplay;

  @Override
  public void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.main);

	addListenerOnButton();

  }

  public void addListenerOnButton() {

	radioSexGroup = (RadioGroup) findViewById(R.id.radioSex);
	btnDisplay = (Button) findViewById(R.id.btnDisplay);

	btnDisplay.setOnClickListener(new OnClickListener() {

		@Override
		public void onClick(View v) {

		        // get selected radio button from radioGroup
			int selectedId = radioSexGroup.getCheckedRadioButtonId();

			// find the radiobutton by returned id
		        radioSexButton = (RadioButton) findViewById(selectedId);

			Toast.makeText(MyAndroidAppActivity.this,
				radioSexButton.getText(), Toast.LENGTH_SHORT).show();

		}

	});

  }
}

Doing this will generate a button which yeild the output of button text. 