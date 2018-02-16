To build and run our code are one and the same. To run our LMS, click on the <>Code tab in the upper left hand corner of the screen. Then on the first line underneath the <>Code words, you will see "ADIDALMS:" and then a website link. Click the website link and you will be redirected to our homepage to sign in to our LMS and see that page. Then follow the user stories under this Wiki tab, but under the User Stories tab and not the Instructions tab. This will be on the left.

The first test that we did on our code was to run it through the W3C Markup Validation Service. We ran the HTML files through this validator and fixed all errors. We also ran our CSS code through the W3C Validation Service and fixed all errors.

We used Snaptest to create automated tests on the site. Snaptest allows you to check and make sure that things show up on the page when it is loaded through its assertion functionality. It also allows you to record a step through of certain actions on the page, and it will create a test for each action performed. 

For the first user story, the test asserts that the logo and the login box show up on the web page. 
For the second user story, the test shows a user typing "user" into the username box.
For the third user story, the test shows a user typing "pass" into the password box; however, the characters are hidden so that no one can tell what the user is typing for security purposes. 
For the fourth user story, the test shows a user typing "user" and "pass" into their respective text fields. Then, the user is taken to the courses homepage, which reveals a list of courses for that specific user.
For the fifth user story, the test shows several different instances of a user entering incorrect or insufficient information. The webpage should throw an error, which refreshes the page and doesn't allow the user to move to the courses homepage. 