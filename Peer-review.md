**Deadline 22.11.2020**

# Project to review

[Success game](https://gitlab.com/ReneLumiste/tarkvaraprojekt)

## Installation test
* There were no released version's of the application so the review is being made based on the last commit on 9th November.
* Although it is an Android app, there was a problem with getting it to work. Android Studio did not recognize it as a Gradle project. This error was prompted because when directly cloning from the repo the root folder is then "tarkvaraprojekt" and if you open it with Android Studio it doesn't work. However the actual root folder is "SuccessGame" where the project is located. So this caused an issue. 

## Code review
* In the class Task there is a variable taskIsDone, which is a String and the comment says true or false. This implies that it can be Boolean type.
* Class FireStoreUtil: 
  1. Function updateUser has unnecessary comments. They are being utilized in the next function.
  2. A lot of the comments are unnecessary as your code is pretty self explanatory. The exception could be made where there are comments like 
`\\enum of: member, mod, admin`.
  3. Why is removeSelfFromGroup commented out? This is the part where a comment helps or just delete the function as a whole.
  4. Function getLevel is empty.
* Class BuddyFragment:
  1. ViewModelProviders is deprecated.
  2. Unused import android.widget.TextView
* Class ProfileFragment:
  1. Unused function newInstance
  2. Again, deprecated code in ViewModelProviders
* Class SettingsFragment:
  1. Same as with ProfileFragment
* Class TaskDetailsActivity:
  1. Line 29, var task is never used. -> `var task = getTask(id)`
* Class TaskFragment:
  1. Unused imports.
  2. Line 138, unused val days.
  3. Function makeWeeklyView on line 256: variables tasksPrimary, tasksAdditional and tasks are never used as they are commented out in the loop.
* Class TeamFragment:
  1. Unused import.
* Class FireStoreUtilTest:
  1. The testCreateTask fails with a message -> `The boolean literal does not conform to the expected type String`
