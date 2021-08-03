 **August 03, 2021**

1. Changed the title of the product as "Build your skills in _`topic`_". There will be no tagline.

2. Changed the reset password logic. User will now be sent an email with the link to reset their password. The user can click on the link to reset.

3. In admin screen, 'Total number of users' will be displayed

4. In admin screen  (Insights), usernames will be used instead of email.

5. In the SignUp form, the user is requested to enter his full name instead of a username.


 **June 04, 2021**

1. Included a 'Skip All' button in the chatbot that skips the remaining terms during the test.

2. Changed the feedback process to include an acknowledgment for the feedback. After the user submits their feedback, they will be shown a 'Thank you' screen. The user can click the home button in the screen to exit the session and go to home page.

3. Reduced the tag cloud in User - Popular responses screen to 20 words. Also increased the font size of the tag cloud. Also reduced the tag cloud in admin - common user responses.

4. In admin - Insights screen, included legend for each colour code in both views (view by users and view by responses). 

5. In admin - Insights screen, changed the table header for 'view by responses' from actual numbers to percentage.


**March 31, 2021**

1. Changed the url to [http://pyskills.com/](http://pyskills.com/). Admin url is [http://pyskills.com/#/admin](http://pyskills.com/#/admin). This will redirect the user directly to the Python test after logging in.

2. Changed the title of the app as 'PySkills' and tagline 'Improve your Python skills'.

3. Included explanation/tutorial of all terms in the 'Explanations' tab of 'Responses and Explanations' page. This uses tinyMCE editor to display the explanations from the sub_topics table. Two new fields are added to the existing tables; one (sub_topic_explaination) in sub_topics table and the other (explanation) in the sub_topics_data table to store the explanations/tutorial of the terms.

4. In the user statistics page, number of terms attempted and skipped by the user were earlier stored using session data. This is now changed to retrieve the attempted and skipped count from the user_words table. This count will be determined for the user attempts within the time delta of one day. 

5. Removed session name  from all pages

6. Moved Feedback from user stats screen to menu drop down (in the header).

7. If the user finishes the test by attempting all the terms, he will be redirected to the 'Responses and Explanation' (word cloud) screen instead of showing the attempts, skips and other stats 

8. In admin screen, removed the section for 'topics'. The admin will now be shown subtopics for Python. He can choose a subtopic and a session for which the test link will be generated.

***

**Jan 14, 2021**

1. Changed the url to [https://kwyk.buildskills.in/](https://kwyk.buildskills.in/). Admin url will be [https://kwyk.buildskills.in/#/admin](https://kwyk.buildskills.in/#/admin)

Admin screen

1. Admin can now autogenerate test link by choosing a topic, subtopic, session(optional). 

2. The test link can be copied to clipboard using the copy button in admin-page2.

3. Admin can filter the statics based on session

Chat Screen

1. Reduced the darkness of send, ? and skip button


***


**Jan 4, 2021**

`_New additions_`

Chat Screen
1.  When the user is directly sent a a topic/subtopic URL, they should be redirected to the chat interface after login (they won't be able to choose a topic).

Admin screen

1. Admin now uses the same topic/subtopic selection screen as used by the user

2. Included login for admin.

`_Bug Fixes_`

Topic selection screen

1. Buttons are sized by topic name lengths to avoid truncation of topics/subtopics

2. Topic and Subtopic names are changed to mixed case

Admin screen

1. Changed the admin layout to use full screen width in laptop
   
`_Pending changes_`

1. Admin should be able to filter statistics based on sessions