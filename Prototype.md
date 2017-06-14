To test this prototype, first navigate here:
https://rollins-eric-webdev.herokuapp.com/project/index.html#!/login

Click register and make a user.

Users are related to users in a many to many relationship.
In order to test this, from the profile page, click the "+" sign in the "Friend List" section
of the page. This will bring you to a list of all users. Click on the "+" to the right of bob.
This will return you to the profile page, but now, Bob's user id (234) is listed under your friend list. 
If you click on the "234" in the friend list, you will be brought to Bob's profile page. This page should show
in the followers list that your new user is now following Bob.

Users are related to courses in a many to many relationship.
To test this, navigate to your profile page, and from there click the "+" sign in the "Content List" section
of the page. Type "math" into the search bar and then click the magnifying class. Click on any of the resulting plus signs and that course's id will be added to the "Content List" section of your user's profile page.