# BG-TaskOrg
This is a practice repo to give an example of how the BG project can be organized moving forward. This includes a potential file structure, task board (for scrums), and text files with instructions for each portion of the game. The idea is to make coding easier for any level of programmer while following coding principles.

<h1> Branches and Scrums </h1>
First of all, there should be two starting branches in the repo; main and Dev. <br>
<i>Dev</i> is for pushing commits most of the time during the project. <br>
<i>main</i> is strictly for <b>operational</b> versions of the game after meetings. Note that operational for our purposes means "a final version after adding features to the game". <br> <br>
The other branches should be named using a scrum, number, and summary system. For example, SCRUM-1-creating-skeleton-files. This means that <b>every task given to a programmer must be on its own individual branch</b>. This is to help solve bugs later on, and it makes it easier to pull pieces from other coders. <br> <br>
I will check later, but first here's a minor breakdown of project structure for completing tasks:<br>

<h3>Epic</h3>
Epics are big ideas for a project. <br>

<h3>Story</h3>
Stories are slightly smaller parts of the Epic. They are normally broken into sentences that explain features that users/developers/marketers/etc. want in the project. Also called "User Stories", because the User side is needed most often.<br>
Examples: <br><i>(1) As a user, I want to have a UI that is easy to understand.</i><br>
<i>(2) As a developer, I want a database that securely holds user information.</i><br>

<h3>Scrum</h3>
Scrums are the features that need to be added that are under each Story. <br>
Examples assuming the Stories above:<br>
<i>(1) Create a settings page</i><br>
<i>(2) Attach MongoDB database to project</i><br>

<h3>Task</h3>
Tasks are the actual tasks that need to be implemented to get a Scrum done.<br>
Examples assuming the Scrums above:<br>
<i>(1) <br>
- Profile picture upload<br>
- Theme picker<br>
- Username/password reset option</i><br>
<i>(2) <br>
- Add connecting Mongo code<br>
- Make password checking logic<br>
- Make password hashing logic<br>
- Set up Mongo clusters</i><br>
