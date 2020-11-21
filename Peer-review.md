**Deadline 22.11.2020**

# Project to review

[Success game](https://gitlab.com/ReneLumiste/tarkvaraprojekt)

## Installation test
* There were no released version's of the application so the review is being made based on the last commit on 9th November.
* Although it is an Android app, there was a problem with getting it to work. Android Studio did not recognize it as a Gradle project. This error was prompted because when directly cloning from the repo the root folder is then "tarkvaraprojekt" and if you open it with Android Studio it doesn't work. However the actual root folder is "SuccessGame" where the project is located. So this caused an issue. 

## Code review
* Class Task line 10: var taskIsDone is a string and the comment says true or false. Shouldn't this be a boolean?
* A lot of the comments in your project are unnecessary as your code is pretty self explanatory. The exception could be made where there are comments like `\\enum of: member, mod, admin` as this might give insight that a first time reader might not know.
* A lot of unused imports in your classes.
* There are also commented out code sections but no explanation as to why.(example: class TasksFragment line 265-267)
* Deprecated versions of code have been used.(example: class TeamFragment line 23: ViewModelProviders is deprecated).
* Class FireStoreUtil
  1. Why is removeSelfFromGroup commented out? This is the part where a comment helps or just delete the function as a whole.
  2. Function getLevel is empty.
* Class FireStoreUtilTest:
  1. The testCreateTask fails with a message -> `The boolean literal does not conform to the expected type String`. This is because the var TaskIsDone is a string as was pointed out before.

## Acceptance test
1. You can create an account to login. Noticed that if you try to create one without a password, it crashes.
2. Tried to Google login, but it crashed after authentication. However, I got an e-mail saying that somebody tried to login from somewhere.
3. Tried to Facebook log in aswell, but it crashed straight away.
4. User can create tasks. The tasks however only appeared on Monday and Tuesday. Can mark them Done and Undone.
5. The Buddy, Settings, Profile and Team views are all empty. It was explained however that their design had to be changed so all of the back-end functionality is there. So based on that currently you cannot create a team aswell.

## Comments
* I noticed you have two Settings options. Don't think both of them are necessary.

![Sidebar](https://i.imgur.com/Kabr9Hy.jpg?2) ![Settings](https://i.imgur.com/hCqkXT6.png?3)