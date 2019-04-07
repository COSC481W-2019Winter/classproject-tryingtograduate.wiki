### Questions:
   * Q1 - What did you work on (complete)since the last SCRUM meeting?
   * Q2 - What (if anything) is blocking you from completing the task in Q1?
   * Q3 - What are you going to work on (complete) before the next scrum Meeting?
### Josh:
   * Q1 - Implemented Mail.php class for MessageQueue phpmailer interface with AWS SES service
   * Q2 - Work may put constraints on my ability to complete tasks in this sprint.
   * Q3 - Debug and test Mail.php preform integration test from Message Dashboard -> DB -> MessageQueue -> SES.
### Tyler:
   * Q1 - We determined what the inconsistency from the AWS server and the DB2 server. Fixed Carrier Table on both servers
   * Q2 - The only thing blocking me this weekend is my independent study, I will be working on it a lot this weeked. 
   * Q3 - I plan to remove the hard coding of the carrier information and allow it to fill from the database.
### Mike:
   * Q1 - Started process to move SES out of sandbox environment and adding validation to sign-in and sign-up pages
   * Q2 - SES migration will take some time, will notify when done.
   * Q3 - Will finish validation work on sign-in/sign-up and replicate for edit contacts page.
### Kristal:
   * Q1 - Coded Send button to send message to Queue and tested successfully.  Added canned alert messages to signUp.php.
   * Q2 - DB2 is down.  All code testing will need to be done on AWS.
   * Q3 - Perform testing for canned messages, carrier population, and remove hard coded groupId on Message Dash.