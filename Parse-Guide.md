# We will sign up for Parse
You need your own parse account to use the template app. Accounts are free, but Parse starts charging after a certain level of activity. For an MVP, you will not reach that threshold.

1. Go to <a href="http://parse.com/" target="_blank">parse.com</a> and click the 'start now for free' button
**IMPORTANT: Right now there is currently no way to create accounts so you should use these login credentials. username: pvsingh94@gmail.com, pw: eecs498w16**
2. Signup and enter an app name. You can change the app name later if you need to.
3. Add a user
**In the Core tab, add a User class.**
![](http://i.imgur.com/zi3u66y.png)
![](http://i.imgur.com/n0hLMDn.png)
![](http://i.imgur.com/y1ZtNEp.png)
**Add a name column** - The name should be 'name' 
![](http://i.imgur.com/EOi16GO.png)
![](http://i.imgur.com/umohE4m.png)
3. Get your keys
**Go to the settings tab. Then go to the keys page.**
![](http://i.imgur.com/1zypkvT.png)
**Copy down the Application ID, JavaScript Key, and REST API keys. Don't publish these because they identify your program to Parse.**
You can simply paste the keys into a word document or some other temporary place. The copy button may not work, but selecting the text, right-clicking and selecting copy should work if this is an issue.
![](http://i.imgur.com/zWMyVOs.png)

Add these keys in your MainActivity.class file under com.parse.exampleapp