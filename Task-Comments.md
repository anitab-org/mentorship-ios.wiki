The Task Comments are developed as a way for easy communication between the mentor and the mentee through the app. Task comments offer an advanced form of chat, automatically allowing for separate channels for the concerned tasks, i.e. each task has separate comments.

The task comments screen is accessed from the relation page, by tapping on any of the task (both - to do and done). The task comments screen fulfills two main purposes - 

#### 1. Fetch and show comments for the task
The task comments screen automatically fetches the required comments and presents them to the user. To keep the comments screen clutter-free and more usable, by default only a fixed number of the latest comments are shown and not all. The user also has the option to expand the list and see all the task comments through the 'Show Earlier' button.

#### 2. Post a new task comment
The screen features an intuitive text field at the bottom to allow the user to post a new taks comment (with an interface in-line with the standard messaging applications). After the operation completes, the task comments are automatically and intelligently refreshed only when required (i.e. for a successful operation). 

![](https://github.com/anitab-org/mentorship-ios/blob/yugantarjain-patch-1/Screenshots/taskComments.001.jpeg)

### Report Violations
A task comment can be reported by a user if they feel it violates the Code of Conduct of the organization. In the task comments screen, the user can use haptic touch/ellipses button on a comment to bring up the menu with the option to Report The Comment. A confirmation alert is shown to the user, after which the backend service is used to report the comment. Currently, a violation is reported by sending en email to the admins with the details of the user who's reporting, the task comment being reported, and the commenter. The backend return a success/failure response which is used by the app to notify the user through an alert.
 
![](https://github.com/anitab-org/mentorship-ios/blob/yugantarjain-patch-1/Screenshots/report-violation-diagram.jpeg)