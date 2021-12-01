# 11/22/21
Initial creation of project repository. Current functionality is limited to reading & writing user input to text files. This feature is intended to evolve into a way to securely
store a user's login information and allow them to log into the app in such a way that their previously created issues are pulled up for them and only them. I started with this
as it seems the simplest feature to create first. Will likely have to find a way to store this info in a database such as SQL as plain text files aren't the most secure things in
the world.


# 11/23/21
User created files (now named after the user and stored as user's name .txt) are now saved to sub directory named User Profiles. This is intended to make it easier to 
test with these files as well as keeps them all in one place to remove clutter from main project directory. As currently shown this will not actually work across devices, but it does get the idea down until I figure out how to reference the path relatively vs as an absolute. Probably should have waited and just committed the relative solution, but ¯\_(ツ)_/¯  

***

 As far as I can tell this has now been fixed. File creation uses relative path finding and should now work on any machine in theory. Next task is to ensure creation of 
 directory UserProfiles if it is not already present. Given the long term plan to move this data onto a database, the fact that this work is all largely a waste of time has not 
 been lost on me. Consider it a proof of concept, and if it works then it'll be moved to a DB.

# 11/24/21
If folder "User Profiles" does not exist, the program will now create it automatically. 
***

At this point the filesystem seems to be doing everything it needs to. Next up is to create an actual login functionality. This will ask the user for a username & password and either validate or invalidate the credentials they input (this is why the file reading/writing came first. That will function as account creation). This will involve parsing the user's text file to find their username/password and checking if the file's information matches the current user input. Will likely cut some fat here by creating one master text file in which all information will be contained. The only reason all the text file's are individual to each user at the moment is simply because that was the easiest thing to get running quickly. I KNOW THIS IS NOT SECURE. Security is not the point right now.

# 11/30/21
Login function now exists in some form. It can currently read a file and "login" a user if the submitted username/password match what is on file. Still need to write this in such a way that it will loop asking you for username/password if submitted info is incorrect, probably up to 5 times each. There's a decent chance I end up redoing this function entirely as I don't really like how I did this, but it'll work for now.
***
With the creation of the login function, I've removed the GetFileContents function as it was mainly for testing purposes and now serves no real purpose.

# 12/1/21
A few things were done today, none of them major. 

* I moved some functions into different classes that I felt were a better fit for what they do, just for organizational purposes. 
* The current main loop of the program will now repeat continuously until the user expressly tells it to close
* Added a proper "quit" function to initial menu selection. In future I may want to have this work from anywhere in the program, but for now it exists 
  like this.
* General cleanup & tidying of code structure

Most immediate need now is to refine the Login function. At present it will log a user in if the correct user/pass are given but it does not properly handle incorrect inputs. Once that's working as it needs to the next object could be to make a way to let a user change their username/password. Although it may be a better idea to save this for a later date and start building the main functionality of what this app is supposed to be, instead of adding account management features for accounts that don't really exist yet. 

***
You may be wondering why I'm spending all this time and effort creating a file system and account functionality for an app that hasn't been built. Surely the core program is more important, and it would be better to create that first right? It's entirely possible that you're correct. This may be a weird roundabout way to build something, but it makes sense to me. My thinking is basically as follows: I want this bug tracker to be able to track user created issues of course, but this could also be used as a general note-taking application that many different users could access from the same machine. It follows, then, that such an app would need to have each individual user's notes saved to their specific profiles so that they and only they could see them. In order to do this, you need accounts and file management. Without those two things working, nothing else works. And if two features are so core to a program that it won't work properly without them, it's better to build them first.


It would have been relatively trivial to build a simple app that takes down notes (or bug issues), saves them to a txt file, and recalls them when asked. Had I started with that, I very well may have lost interest and stopped there due to how boring that sounds. This is much more ambitious. I want this to be a fully functioning program with everything you would expect out of something like this, GUI and all. There will be networking to think about, it may be able to text you reminders, you should be able to send specific issues to specific people & projects, etc. None of that happens if I get bored making something simple. 
