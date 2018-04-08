# Table of Contents

  + [Task Basics](#task-basics)
    - [UC 01.01.01: Add Tasks](#add-tasks)
    - [UC 01.01.02: Set Task Name Length](#set-task-name-length)
    - [UC 01.01.03: Set Task Comment Length](#set-task-comment-length)
    - [UC 01.02.01: View Tasks](#view-tasks)
    - [UC 01.03.01: Edit Tasks](#edit-tasks)
    - [UC 01.04.01: Delete Tasks](#delete-tasks)
  + [Task Details](#task-details)
    - [UC 02.01.01: View Task Details](#view-task-details)
    - [UC 02.02.01: Display Task Status](#display-task-status)
  + [User Profile](#user-profile)
    - [UC 03.01.01: Create Profile](#create-profile)
    - [UC 03.02.01: Edit Contact Information](#edit-contact-information)
    - [UC 03.03.01: Retrieve Contact Information](#retrieve-contact-information)
  + [Searching](#searching)
    - [UC 04.01.01: Search for Tasks](#search-for-tasks)
    - [UC 04.02.01: Show Task Details](#show-task-details)
  + [Task Bidding](#task-bidding)
    - [UC 05.01.01: Bid on Tasks](#bid-on-tasks)
    - [UC 05.02.01: Provider View Tasks](#provider-view-tasks)
    - [UC 05.03.01: Notify of Bid](#notify-of-bid)
    - [UC 05.04.01: Requester View Tasks](#requester-view-tasks)
    - [UC 05.05.01: Show Bid for Posted Task](#show-bid-for-posted-task)
    - [UC 05.06.01: Accept Bid for Posted Task](#accept-bid-for-posted-task)
    - [UC 05.07.01: Decline Bid for Posted Task](#decline-bid-for-posted-task)
  + [Task Assigned](#task-assigned)
    - [UC 06.01.01: View Assigned Task List](#view-assigned-task-list)
    - [UC 06.02.01: View Assigned Task Details](#view-assigned-task-details)
  + [Task Done](#task-done)
    - [UC 07.01.01: Set Task Status from "assigned" to "Done"](#set-task-status-to-done)
    - [UC 07.02.01: Set Task Status from "assigned" to "Requested"](#set-task-status-to-requested)
    - [UC 07.03.01: Set Task Status from "assigned" to "bidded"](#set-task-status-to-bidded)
  + [Offline Behaviour](#offline-behaviour)
    - [UC 08.01.01: Offline Add or Edit](#offline-add-or-edit)
  + [Photographs](#photographs)
    - [UC 09.01.01: Attach Photos](#attach-photos)
    - [UC 09.02.01: View Photos](#view-photos)
    - [UC 09.03.01: Limit Photo Size](#limit-photo-size)
  + [Geolocation and Maps](#geolocation-and-maps)
    - [UC 10.01.01: Specify Geolocation](#specify-geolocation)
    - [UC 10.02.01: View Task Geolocation](#view-task-geolocation)
    - [UC 10.03.01: See Map of All Tasks](#see-map-of-all-tasks)
  + [Wow Factor: Ratings](#ratings)
    - [UC 11.01.01: Post Rating](#post-rating)
    - [UC 11.02.01: View Other Rating](#view-rating)
    - [UC 11.03.01: View Own Rating](#view-rating-own)
## Task Basics <a id="task-basics"></a>
### UC 01.01.01: Add Tasks <a id="add-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Add Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Add a task to the current list of tasks.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Requester clicks on the create task button on the main menu screen.</td>
</tr>
<tr>
<td>Precondition</td>
<td>Requester wishes to add a new task.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The new task has been added.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>Requester clicks on the create new task button. </li>
<li>System brings them to a page where requester can input the title of their task, description, and have a default status of task: requested. </li>
<li>Requester enters title of the task.</li>
<li>Requester enters description of task.</li>
<li>Requester clicks the save button.</li>
<li>System brings back requester to main screen.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td> <li> If the user inputs more than 30 characters for title: See UC 01.01.02 </li>
<li>If the user inputs more than 300 characters for the description: See UC 01.01.03</li>
<li> If there are any missing fields, system prompts user to type them in based on which field was not entered </li>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 01.01.01 <br />
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.

US 01.01.02 <br />
As a task requester, I want the maximum length of the task title to be at least 30 characters.

US 01.01.03 <br />
As a task requester, I want the maximum length of the task description to be at least 300 characters.

US 08.01.01 <br />
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

US 09.01.01 <br />
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

</td>
</tr>
</table>

### UC 01.01.02: Set Task Name Length <a id="set-task-name-length"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Set Task Name Length</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Requester</td>
</tr>
<tr>
<td>Goal</td>
<td>To check the length of a title and make sure it's less than or equal to 30 characters.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester saves their new task with a name</td>
</tr>
<tr>
<td>Precondition</td>
<td>Name length is unvalidated</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Name length is validated</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>Requester clicks on the create task button in the main menu. </li>
<li>System brings them to a page where requester can input the name of their task, description, and have task status: requested. </li>
<li>Requester enters name of the task.</li>
<li>Requester enters other mandatory field data.</li>
<li>Requester saves the task</li>
<li>The system validates the name length, one of two things happen:</li>
<li>Option 1: <br />the name provided is less than or equal to 30 characters <br /> the task is saved</li>
<li>Option 2: <br />the name is longer than 30 characters <br /> the systems displays an error message</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If no name is entered, an error message appears<br />
If the name is longer than 30 characters, an error message appears<br />
The error message must continue to appear each time the save button is pushed so long as the name field does not meet the requirements<br />
The error message must be able to recognize when more than 1 field has an error<br />
The error message will help the user properly fill out the task information</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 01.01.02 <br />
As a task requester, I want the maximum length of the task title to be at least 30 characters.

US 01.01.01 <br />
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.

US 01.03.01 <br />
As a task requester, I want to edit the details for any one of my tasks.

</td>
</tr>
</table>

### UC 01.01.03: Set Task Comment Length <a id="set-task-comment-length"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Set Task Comment Length</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Requester</td>
</tr>
<tr>
<td>Goal</td>
<td>To check the length of a comment and make sure it's less than or equal to 300 characters.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester saves a task with a comment</td>
</tr>
<tr>
<td>Precondition</td>
<td>Comment length is unvalidated</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Comment length is validated</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>Requester clicks on the create task button in the main menu screen. </li>
<li>System brings them to a page where requester can input the name of their task, description, and have task status: "requested". </li>
<li>Requester enters comment of the task.</li>
<li>Requester enters other mandatory field data.</li>
<li>Requester saves the task</li>
<li>The system validates the comment length, one of two things happen:</li>
<li>Option 1: <br />the comment provided is less than or equal to 300 characters <br /> the task is saved</li>
<li>Option 2: <br />the comment is longer than 300 characters <br /> the systems displays an error message</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If no comment is entered, an error message appears<br />
If the comment is longer than 300 characters, an error message appears<br />
The error message must continue to appear each time the save button is pushed so long as the comment field does not meet the requirements <br />
The error message must be able to recognize when more than 1 field has an error<br />
The error message will help the user properly fill out the task information</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 01.01.03 <br />
As a task requester, I want the maximum length of the task description to be at least 300 characters.

US 01.03.01 <br />
As a task requester, I want to edit the details for any one of my tasks.

US 01.01.01 <br />
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.
</td>
</tr>
</table>

### UC 01.02.01: View Tasks <a id="view-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>View Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>
Task Requester
</td>
</tr>
<tr>
<td>Goal</td>
<td>
View a list of tasks.
</td>
</tr>
<tr>
<td>Trigger</td>
<td>
Requester clicks the task dashboard button on the main menu.
</td>
</tr>
<tr>
<td>Precondition</td>
<td>
Requester wishes to view their list of requested tasks.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>
Requester is brought to screen where they can see all their tasks.
</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol> <li>Requester clicks the task dashboard button. </li>
<li>System brings them to screen where they can see list of their tasks on the "My Tasks" tab.</li>
<li>Requester can see the task title.</li>
<li>Requester can see the status of the task.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>
If there are no requested tasks, the screen would be blank.
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>
US 01.02.01 <br />
As a task requester, I want to view a list of my tasks, with their titles and statuses.
</td>
</tr>
</table>

### UC 01.03.01: Edit Tasks <a id="edit-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>
Edit Tasks
</td>
</tr>
<tr>
<td>Actors</td>
<td>
Task Requester
</td>
</tr>
<tr>
<td>Goal</td>
<td>
Requester edits details of their task.
</td>
</tr>
<tr>
<td>Trigger</td>
<td>
User clicks on the edit button in their task details screen.
</td>
</tr>
<tr>
<td>Precondition</td>
<td>
Requester wishes to edit their existing task.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>
The screen of all their tasks has been revised to show the changes and the database has been changed also to reflect this.
</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Requester clicks on the edit button.</li>
<li>System brings them to a page where requester can change the name of their task, description.</li>
<li>Requester changes name of the task.</li>
<li>Requester changes description of task.</li>
<li>Requester clicks the save button.</li>
<li>System reflects changes to the database and the view tasks screen showing these changes.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>
<li>If task status is not "requested", system notifies user that they are unable to edit their task</li>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 01.03.01 <br />
As a task requester, I want to edit the details for any one of my tasks.

US 08.01.01 <br />
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

US 09.01.01 <br />
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

</td>
</tr>
</table>

### UC 01.04.01: Delete Tasks <a id="delete-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requestor</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requester can delete a task they have posted.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When viewing a task details, pressing the delete button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>Task requester wants to delete a task.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The selected task is deleted.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Requester opens a task to be viewed in the dashboard.</li>
<li>Requester presses delete button.</li>
<li>Upon clicking it the selected task is deleted.</li>
<li>The requester is brought back to their dashboard.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 01.04.01 <br />
As a task requester, I want to delete a task of mine.</td>
</tr>
</table>

## Task Details <a id="task-details"></a>
### UC 02.01.01: View Task Details <a id="view-task-details"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>View Task Details</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester and provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters and providers can view the details of a task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When a task is pressed from the overall list of tasks either in the "Your Posts" or "To Solve" tabs, it opens in a new screen with the task details.</td>
</tr>
<tr>
<td>Precondition</td>
<td>Requester or provider wants to see the details of a task.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The selected task details are presented in a new screen.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>A user selects a task from either the "Your Posts" or "To Solve" tabs in the Dashboard screen.</li>
<li>The tasks details are opened in a new screen. These details include:
<ol><li>title</li>
<li>description</li>
<li>status</li>
<li>lowest bid (if any)</li>
<li>And other possible options like updating bid, contact info of the other user etc. depending if it was a provider or requester task</li>
</ol></li> 
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A -- A user can not select a task that are not associated with themselves.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 02.01.01 <br />
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

US 02.02.01 <br />
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

</td>
</tr>
</table>

### UC 02.02.01: Display Task Status <a id="display-task-status"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Display Task Status</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester and provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters and providers can view the status of a task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When either the dashboard,search, or task details screen, task(s) will be displayed with their status</td>
</tr>
<tr>
<td>Precondition</td>
<td>Requester or provider wants to see the status of a task.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>User can see the status of tasks.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>From the dashboard or search screen, the user can shift their focus to the “status” display field found there.</li>
<li>If a task has been clicked on to view its details, they can see the status of their task they have put out or have been associated with through another user's task.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 02.02.01 <br />
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

US 02.01.01 <br />
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).
</td>
</tr>
</table>

## User Profile <a id="user-profile"></a>
### UC 03.01.01: Create Profile <a id="create-profile"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Create Profile</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Goal</td>
<td>Users can create a profile with unique username and contact information.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The user clicks on the "Don't have an account" button in the login screen and fills out the details.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The user's information and profile are not in the system.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The user's information and profile are in the system.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The user clicks on the  "Don't have an account" button in the login screen.</li>
<li>He/she fills out their contact information.</li>
<li>He/she clicks on the Sign Up button.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>User inputs less than 8 characters for their username. System them prompts user to change their username to be 8 or more characters long
<li>If the user is missing either one,some, or all of the username, email, or phone number field, the system will prompt them to enter them.</li>
<li>If the user has an incorrect email format, the system would try to validate it and fail, then prompt user to enter them correctly.</li>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 03.01.01 <br />
As a user, I want a profile with a unique username and my contact information.

US 03.01.02<br />
As a user, I want the maximum length of a username to be at least 8 characters.

US 03.01.03<br />
As a user, I want the contact information to include an email address and a phone number.
</td>
</tr>
</table>

### UC 03.02.01: Edit Contact Information <a id="edit-contact-information"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Edit Contact Information</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Goal</td>
<td>Users can edit the contact information in their profiles.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The user clicks on the person profile head icon in the main screen, and edits their details.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The user's information and profile are not edited.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The user's information and profile are edited.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The user clicks on the  person profile head icon in the main screen button.</li>
<li>He/she edits the details that includes the phone number and email.</li>
<li>He/she clicks on the update profile button.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><li>If the user is missing either one,all of the email, or phone number fields, the system will prompt them to enter them.</li>
<li>If the user has an incorrect email format, the system would try to validate it and fail, then prompt user to enter them correctly.</li></td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 03.02.01 <br />
As a user, I want to edit the contact information in my profile.

US 03.01.03<br />
As a user, I want the contact information to include an email address and a phone number.
</td>
</tr>
</table>

### UC 03.03.01: Retrieve Contact Information <a id="retrieve-contact-information"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Retrieve Contact Information</td>
</tr>
<tr>
<td>Actors
</td>
<td>User</td>
</tr>
<tr>
<td>Goal</td>
<td>Whenever a username is shown, users can retrieve and see its corresponding contact information.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The user clicks on task details screen.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The username's information is not shown.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The username's information is shown.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The user clicks on the task details screen for any task that they have not created themselves.</li>
<li>The requester/provider's username with their contact info will be shown along with the task details itself.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If a user clicks on their own created task whose status is "requested", no other contact info would be shown.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 03.03.01 <br />
As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
</td>
</tr>
</table>


## Searching <a id="searching"></a>
### UC 04.01.01: Search for Tasks <a id="search-for-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Search for Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Task providers can view all tasks whose description contains the specified keywords.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider types a set of keywords in the search bar and clicks on the search button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task provider wants to view tasks whose description contains specified keywords.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>All tasks whose description contains the specified keywords are presented in a listview, each with status: requested or bidded.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li> The task provider enters a set of keywords in the SEARCH bar in the Solve task screen.</li>
<li>He/she clicks on the SEARCH button.</li>
<li> A list of the tasks with the specified keywords will be displayed on the screen, with each task’s status: requested or bid.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If the task provider clicks on the SEARCH button without typing a set of keywords in the SEARCH bar, an error message will pop up on the screen prompting the participant to enter a keyword / keywords.
<li>If the participant has not searched for any task after the application is refreshed, nothing but the SEARCH bar and the SEARCH button is displayed on the screen.</li>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 4.01.01<br />
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bid, whose description contains all the keywords.</td>
</tr>
</table>

### UC 04.02.01: Show Task Details <a id="show-task-details"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Show Task Details</td>
</tr>
<tr>
<td>Actors</td>
<td>Task provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Task providers can view all tasks whose description contains the specified keywords, each task with its task requester username, title, status, lowest bid so far (if any).</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider types a set of keywords and clicks on the SEARCH button, then clicks on a task shown in the search results.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task provider wants search results to show each task with its task requester username, title, status, lowest bid so far (if any).
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>All tasks whose description contains the specified keywords are presented in a listview, each with its task requester username, title, status, lowest bid so far (if any).</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task provider enters a set of keywords in the SEARCH bar.</li>
<li>He/she clicks on the SEARCH button.</li>
<li>A list of the tasks with the specified keywords will be displayed on the screen, each task with its: 
<ol><li>Task requester username</li>
<li>Title</li>
<li>Status</li>
<li> Lowest bid so far (if any)</li>
</ol></li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If the task provider clicks on the SEARCH button without typing a set of keywords in the SEARCH bar, an error message will pop up on the screen prompting the participant to enter a keyword / keywords.</td>
<li>If the participant has not searched for any task after the application is refreshed, nothing but the SEARCH bar and the SEARCH button is displayed on the screen.</li>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 4.02.01<br />
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).</td>
</tr>
</table>

## Task Bidding <a id="task-bidding"></a>
### UC 05.01.01: Bid on Tasks <a id="bid-on-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Bid on Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Task providers can make a bid on a given task with status: requested or bid, using a monetary amount.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider types a monetary amount on the input box and clicks on the BID button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task provider wants to make a bid on a given task with status: requested or bid, using a monetary amount.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The task provider has made a bid on a given task now with status: bid, using a monetary amount.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task provider clicks on the task on the screen.</li>
<li>He/she enters a monetary amount on the input box.</li>
<li>He/she clicks on the BID button.</li>
<li>The status of the task changes to “bid”.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>The task provider cannot bid on a task if it is requested by him/her.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 5.01.01<br />
As a task provider, I want to make a bid on a given task with status: requested or bid, using a monetary amount.</td>
</tr>
</table>

### UC 05.02.01: Provider View Tasks <a id="provider-view-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Provider View Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task provider </td>
</tr>
<tr>
<td>Goal</td>
<td>Task provider can view a list of tasks that this provider have bidded on,each with its task requester username, title, status, lowest bid so far, and his bid.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task provider clicks the view tasks button and then clicks the "TO SOLVE" tab.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task provider wants to view the list of tasks that he/she have bidded on.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Task provider sees the list of the tasks with its task requester username, title, status, lowest bid so far, and his bid.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task provider clicks on the my tasks tab.</li>
<li>The task provider clicks on "TO SOLVE" tab.</li>
<li>It shows the list of tasks with status, requested or bidded with detail. 
<ol><li>Bidded on tasks:
<ol><li>Task requester username</li>
<li>Title</li>
<li>Status</li>
<li>Lowest bit so far (if any)</li></ol><li>My bid</li></li>
</ol></li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>The provider haven't placed any bids on any tasks.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 05.02.01<br />
As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.</td>
</tr>
</table>

### UC 05.03.01: Notify of Bid <a id="notify-of-bid"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Notify of Bid</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Notify the task requester when there is a new bid on the request.</td>
</tr>
<tr>
<td>Trigger</td>
<td>A task provider bids on a task.</td>
</tr>
<tr>
<td>Precondition</td>
<td><ol><li>The task is posted by the task requester.</li>
<li>he task provider bids on the task.</li></ol></td>
</tr>
<tr>
<td>Postcondition</td>
<td>A notification is sent to the task requester.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Task provider bids on the task.</li>
<li>The notification is sent to the task requester.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 05.03.01<br />
As a task requester, I want to be notified of a bid on my tasks.</td>
</tr>
</table>

### UC 05.04.01: Requester View Tasks <a id="requester-view-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Requester View Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requester can view a list of tasks with the bidding status of each task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester clicks the view tasks button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task requester wants to view the list of tasks with status.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Task requester sees the list of the tasks with status.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task requester clicks on the my tasks tab.</li>
<li>It shows the list of tasks with bidding status, with one or more bids on each task.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>The task requester does not have any bids on the task.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 05.04.01<br />
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.</td>
</tr>
</table>

### UC 05.05.01: Show Bid for Posted Task <a id="show-bid-for-posted-task"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Show Bid for Posted Task</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters can see the bids made on a posted task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The requester navigates to the personal task page using button or notification.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The requester wants to see the bids made on their post.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The requester has a viewable list of bids made on their post.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The requester heads into their personal task activity.</li>
<li>They navigate into their posted tasks page/tab.</li>
<li>The list of tasks pops up and on click, a task detail activity  revealing the task details and bids shows up.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><ol><li>There is no task.</li>
<li>There are no bids.</li></ol></td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 05.05.01<br />
As a task requester, I want to view the bids on one of my tasks.</td>
</tr>
</table>

### UC 05.06.01: Accept Bid for Posted Task <a id="accept-bid-for-posted-task"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Accept Bid for Posted Task</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters can accept a bid on a posted task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The requester presses on a bid to accept it.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The requester wants to accept a bid on their task details page.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The requester accepts a bid, in turn changing the state of the task to "assigned" and the status of this bid to "accepted" and declining all other bids and setting the status of these bids to "declined",which prevents other providers place more bids or update bids. </td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The requester clicks on a bid they want to accept on the task details page.</li>
<li>The requester clicks on "accept" button./li>
<li>System navigate back to task details page.</li>
<li>System change the state of this task to "assigned" and displays bids with one "accepted" bids and all other bids with status "declined".</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><ol><li>There are no bids.</li>
<li>There is no task.</li>
<li>The task is already assigned or completed.</li>
</ol></td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 05.06.01<br />
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and declining any other bids on that task.</td>
</tr>
</table>

### UC 05.07.01: Decline Bid for Posted Task <a id="decline-bid-for-posted-task"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Decline Bid for a Posted Task</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters can decline a bid.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The requester clicks on a bid in task details page and clicks on declined button inside bid details dialog.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The requester wants to decline a bid on the task details page.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The requester declines a bid, resulting in continued flow for the task with continued updates to the task. More bids can still be placed.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The user goes to the task details page to see the bids on the task.</li>
<li>The requester clicks on a bid that he/she wants to decline.</li>
<li>System navigates back to task details page</li>
<li>System changes the status of this bid to "declined"</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><ol><li>There is no task.</li>
<li>The task has a state other than "bidded" .</li>
<li>The bid has been declined already .</li>
</ol>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 05.07.01<br />
As a task requester, I want to decline a bid on one of my tasks.Declining may be done by marking the bid as such or hiding it.</td>
</tr>
</table>

## Task Assigned <a id="task-assigned"></a>
### UC 06.01.01: View Assigned Task List <a id="view-assigned-task-list"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>View Assigned Task List</td>
</tr>
<tr>
<td>Actors</td>
<td>Task provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Was providers can view list of assigned tasks.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Provider clicks.</td>
</tr>
<tr>
<td>Precondition</td>
<td>Provider wishes to see their assigned tasks.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>List of assigned tasks are displayed.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Provider navigates to screen with their assigned tasks.</li>
<li>System brings up their list of assigned tasks and are displayed.</li>
<li>The details for that task are displayed.</li>
<li>The details include:
<ol><li>Task requester username</li>
<li>Title</li>
<li>Status</li>
<li>Accepted bid/li>
</ol></li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If there are no assigned tasks then a blank screen would be shown.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 06.01.01<br />
As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.</td>
</tr>
</table>

### UC 06.02.01: View Assigned Task Details <a id="view-assigned-task-details"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>View Assigned Task Details</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters can see the details of a task that has been accepted.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester views details of an accepted task.</td>
</tr>
<tr>
<td>Precondition</td>
<td>User cannot see details of a given task.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>User can see details of a given task.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Task requester navigates to screen with the tasks they have posted.</li>
<li>User selects view for accepted tasks.</li>
<li>User selects a specific task from the list of posted and accepted tasks.</li>
<li>The details for that task are displayed.</li>
<li>The details include:
<ol><li>Status (set to “assigned”)</li>
<li>Task provider username</li>
<li>Title</li>
<li>Accepted bid</li>
</ol></li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A - A user cannot see the details of a task that does not exist.</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 06.02.01<br />
As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.</td>
</tr>
</table>

## Task Done <a id="task-done"></a>
### UC 07.01.01: Set Task Status from "assigned" to "Done" <a id="set-task-status-to-done"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Set Task Status from "assigned" to “Done”</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>To change the status of a completed task to “done”.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester changes status of task.</td>
</tr>
<tr>
<td>Precondition</td>
<td>Task status is “assigned”.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Task status is “done”.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Task requester navigates to screen with the tasks they have posted.</li>
<li>User selects view for accepted tasks.</li>
<li>User selects a specific task from the list of posted and accepted tasks.</li>
<li>The details for that task are displayed.</li>
<li>At the bottom of the screen, there is a button that reads “mark as completed”.</li>
<li>Upon pressing this button, a popup reading “confirm that this task has been completed” with options “yes” and “no”.</li>
<li>If the user selects “yes”:<ol>
<li>The status of the task is changed.</li>
<li>Its details screen is once again display.</li>
<li>The “mark as completed” button is gone.</li></ol></li>
<li>If the user selects “no”:<ol>
<li>The status of the task is not changed.</li>
<li>The details screen is displayed again.</li>
<li>The “mark as completed” button remains active.</li></ol></li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>The task has a state other than "assigned</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 07.01.01<br />
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.</td>
</tr>
</table>

### UC 07.02.01: Set Task Status from "assigned" to "Requested" <a id="set-task-status-to-requested"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Set Task Status from "assigned" to "Requested"</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>TTask requester can set the status of a task with state "assigned" to "requested".</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester clicks on "reassign" button</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task has the previous (“assigned”) status and the task only has one bid.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The status of the task is set to “requested”.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task requester clicks on a task with state "assigned".</li>
<li>System navigates to task detailed page.</li>
<li>The task requester clicks on "reassign" button</li>
<li>System hides "reassign" and "FINISH TASK" button, change the state of the task to "requested" and change the status of the bid to "declined".</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><ol><li>The task has state other than "assigned"</li>
<li>The task has more than one bids.</li>
</ol>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 07.02.01<br />As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed and there are no other bids on it.</td>
</tr>
</table>

### UC 07.03.01: Set Task Status from "assigned" to "bidded" <a id="set-task-status-to-bidded"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Set Task Status from "assigned" to "bidded"</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>TTask requester can set the status of a task with state "assigned" to "bidded".</td>
</tr>
<tr>
<td>Trigger</td>
<td>Task requester clicks on "reassign" button</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task has the previous (“assigned”) status and the task has more than one bid.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The status of the task is set to “bidded”.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task requester clicks on a task with state "assigned".</li>
<li>System navigates to task detailed page.</li>
<li>The task requester clicks on "reassign" button</li>
<li>System hides "reassign" and "FINISH TASK" button, change the state of the task to "bidded" and change the status of the bid to "declined".</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><ol><li>The task has state other than "assigned"</li>
<li>The task has only one bids.</li>
</ol>
</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 07.03.01<br />As a task requester, I want to set a task with status: assigned to have status: bidded, when it is not completed and there are other bids on it.</td>
</tr>
</table>

## Offline Behaviour <a id="offline-behaviour"></a>
### UC 08.01.01: Offline Add or Edit <a id="offline-add-or-edit"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Offline Add or Edit</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Add or edit when the device is not connected to network, then synchronize once it is connected.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The requester clicks on add or edit while offline.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The device is offline.</td>
</tr>
<tr>
<td>Postcondition</td>
<td><li>The changes are synchronized.</li>
<li>The deviance is connected to the internet.</li></td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The task requester clicks on: <ol>
<li>Edit button for a task.</li>
<li>Add button for a new task.</li></ol></li>
<li>The task requester edits/adds the title of the task.</li>
<li>The task requester edits/adds a brief description of the task.</li>
<li>The task requester sets the status of the task.</li>
<li>The device connects to the network.</li>
<li>All the changes is synchronized.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>The task is not able to synchronize after connected to the network .</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 08.01.01<br />
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

US 01.01.01 <br />
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.

US 01.03.01 <br />
As a task requester, I want to edit the details for any one of my tasks
</td>
</tr>
</table>

## Photographs <a id="photographs"></a>
### UC 09.01.01: Attach Photos <a id="attach-photos"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Attach Photos</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requester can optionally attach one or more photographs as further viewable details to their task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task requester clicks on the camera icon in the Create Task screen.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task requester wants to optionally attach one or more photographs as further viewable details to their task..</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The task requester has successfully attached one or more photographs as further viewable details to a task of mine.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li> The task requester logs in with their username</li>
<li>Clicks on the create task button./li>
<li>Clicks on the camera icon on the top bar of the screen.</li>
<li>The application goes to the camera app</li>
<li>The task requester takes one or more photos.</li>
<li>He/she clicks on the Add task button after filling in the task details.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If the task requester has not allowed the application to have access to the camera and clicks on the camera icon:<ol><li>An error message will pop up: “FunkyTasks does not have access to the camera. To enable access, go on settings.”</li>
<li>He/she will not be able to upload photos until access is enabled.</li></ol>
<li>If there are more than 10 photos to a task, system will prompt user that they are not allowed to do that.</li>

</td>

</tr>
<tr>
<td>Related User Stories</td>
<td>US 09.01.01<br />
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.
US 09.01.02 <br />
As a task requester, I want the maximum number of photographs that can be attached to a task to be at least 10.

</td>
</tr>
</table>

### UC 09.02.01: View Photos <a id="view-photos"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>View Photos</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester and task provider</td>
</tr>
<tr>
<td>Goal</td>
<td>Task requesters and task providers can view any attached photograph for a task.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The user clicks on the gallery icon in either the task details for the requester or provider screen.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The user wants to view any attached photograph for a task.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The user is able to view any attached photograph for a task.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>The user clicks on the task in their dashboard view.</li>
<li>The user clicks on the galley icon in the top bar of the task details screen.</li>
<li>If there is any attached photograph: <ol>
<li>The user can now view the found photograph.</li>
<li>If there is more than one photograph, the user can swipe left to view the rest of the photos.</li>
<li>Can click the back button to go back to task details screen.</li>
</ol></li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><li>If there are no photos available:</li>
<li>The system will notify the user that there are no photos.</li></td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 09.02.01<br />
As a task requester or provider, I want to view any attached photograph for a task.
</td>
</tr>
</table>

### UC 09.03.01: Limit Photo Size <a id="limit-photo-size"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Limit Photo Size</td>
</tr>
<tr>
<td>Actors</td>
<td>Sys admin</td>
</tr>
<tr>
<td>Goal</td>
<td>Have a limited picture upload size set by sys admin.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When the user clicks on add or edit task completed button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The photographs do not have a fixed size.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The limit for postable photographs becomes 65536 bytes.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>User tries to click the finish add/edit task button after attaching a photograph.</li>
<li>System notifies user that photo size it’s too big.</li>
<li>Sys admin sets this restriction in code.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 09.03.01<br />
As a sys admin, I want each photograph to be under 65536 bytes in size.</td>
</tr>
</table>

## Geolocation and Maps <a id="geolocation-and-maps"></a>
### UC 10.01.01: Specify Geolocation <a id="specify-geolocation"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Specify Geolocation</td>
</tr>
<tr>
<td>Actors</td>
<td>Task requester</td>
</tr>
<tr>
<td>Goal</td>
<td>To be able to input geolocation details for task using maps API.</td>
</tr>
<tr>
<td>Trigger</td>
<td>In the create task screen, task requester can click the addd location button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task has no information about geodetails.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The task has a location.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol><li>Requester navigates to the create task button on the main screen.</li>
<li>Requester clicks on add location button.</li>
<li>Requester selects geodetails using maps API integration by clicking on the screen where they want the location marker to be.</li>
<li>Requester inputs rest of the task details and clicks save.</li>
</ol>
</td>
</tr>
<tr>
<td>Exceptions</td>
<td><ol><li>User does not allow google maps permissions</li>
<li>System does not allow user to add location then.</li></ol></td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 10.01.01<br />
As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.</td>
</tr>
</table>

### UC 10.02.01: View Task Geolocation <a id="view-task-geolocation"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>View Task Geolocation</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Requester and Task Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>The task requester or provider can view any geo location for a task, on a map.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task requester or provider clicks on the view location button.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The geolocation of the task is not shown on the screen.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The geolocation of the task is shown on the screen.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The task requester or provider clicks on the view location button in their respective task details screen.</li>
<li>The geolocation of the task is shown on the screen.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>If there is no location: System notifies user that there is no location for the task</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 10.02.01 <br />
As a task requester or provider, I want to view any geo location for a task, on a map.
</td>
</tr>
</table>


### UC 10.03.01: See Map of All Tasks <a id="see-map-of-all-tasks"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>See Map of All Tasks</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>The task provider can see a map of all tasks that have locations, with status: requested or bid, that are within 5 km of my current location.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider clicks on the map button in the search task screen.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The map of all tasks that are within 5 km of current location is not shown on the screen.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The map of all tasks that are within 5 km of current location is shown on the screen.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The task provider clicks on the map button in the search task screen.</li>
<li>The map of all tasks that have locations, with status: requested or bid, that are within 5 km of current location is shown on the screen.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 10.03.01 <br />
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bid, that are within 5 km of my current location.

US 10.02.01 <br />
As a task requester or provider, I want to view any geo location for a task, on a map.
</td>
</tr>
</table>

## Wow Factor: Ratings <a id="ratings"></a>
### UC 11.01.01 Post Rating <a id="post-rating"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Give the solver a rating</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>The task provider can see a rating bar with which they can give the solver a rating b/w 0 and 5.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider clicks on "finish task"</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task provider has accepted a bid</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The rating bar sends the rating to the solver user data for calculation.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The task provider clicks on the "finish task" button.</li>
<li>The task provider sets a rating on the screen and clicks the "rate!" button.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 11.02.01 <br />
As a task provider, I want to be able to view a bidder's rating.

US 11.03.01 <br />
As a task requester or provider, I want to be able to view my own rating.
</td>
</tr>
</table>

### UC 11.02.01 View Other Rating <a id="view-rating"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>See the ratings of a bidder</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>The task provider can see a rating for the bidder in question.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider clicks on a bid.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The task provider has accessed the task page from the dashboard.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The provider can see the rating of the bidder.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The task provider clicks on bid on the task.</li>
<li>The task provider can see the bidder's rating.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 11.01.01 <br />
As a task provider, I want to be able to give a bidder a rating.

US 11.03.01 <br />
As a task requester or provider, I want to be able to view my own rating.
</td>
</tr>
</table>

### UC 11.03.01 View Own Rating <a id="#view-rating-own"></a>
<table>
<tr>
<th>Item</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>See the ratings of same user.</td>
</tr>
<tr>
<td>Actors</td>
<td>Task Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>The user can see their own rating.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The task provider clicks on "edit profile" page.</td>
</tr>
<tr>
<td>Precondition</td>
<td>The user needs to see their own rating.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The user can see their own rating.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td> 
<ol> 
<li>The task provider/bidder goes to "edit profile" page.</li>
<li>The task provider/bidder can see their own rating.</li>
</ol
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>N/A</td>
</tr>
<tr>
<td>Related User Stories</td>
<td>US 11.02.01 <br />
As a task provider, I want to be able to see a bidder's rating.

US 11.01.01 <br />
As a task requester, I need to be able to rate a bidder after the task is completed.
</td>
</tr>
</table>


## WOW factor proposal</a> 

Ratings system for each user that depicts their overall 
funkiness on a scale from 0 to 5 bananas. 
Each task requester would give a provider their rating when
they are done the requested task based on the requester's 
judgement for how well the provider did their job.