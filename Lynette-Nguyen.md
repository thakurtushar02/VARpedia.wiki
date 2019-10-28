# Assignment 3 Work Log
## 28/10/19 - Group Meeting
* Continued adding comments to source code
* Fixed issues with the user manual
* Merged individual progress for the final version of application
## 27/10/19
* Commented source code
* Discussed the possibility of adding a Finish Quiz button so that users can end it prematurely. Options were to either have the button send the user back to the start screen immediately, or to have it send user to the end screen where they could decide to play again or go back to start screen. We decided to implement the latter.
* Also decided to remove Learn tab refreshing when selected in favour of having the Finish Quiz button
* Implemented colour change to quiz numbers to show user which question they are currently on
* Refactored Learn class by separating quiz GUI and logic into separate methods
* Changed Questions to QuestionSet based on feedback
* Discussed changing Progressbar to ProgressIndicator so that it doesn't look so awkward
## 23/10/19 - Group Meeting
* Discussed faults that needed fixing before the presentation
* Fixed quiz bug that occurs when deleting a creation in the middle of the quiz. Settled on having creation deletion only deleting the creation instead of also deleting the quiz video as the simplest fix
* Added colour feedback to answer buttons for correct/incorrect answers. At first I tried colouring the whole button, but decided to go for changing the border colour instead so it wouldn't clash with question number colouring
* Sometimes answers options are repeated so added a mechanism to prevent option double-ups 
## 13/10/19
* Added video component to the learning tab
* Added functionality to create questions based on pre-existing creations
## 12/10/19 - Group Meeting
* Discussion on the look and feel of the GUI
* Added Question.java and Questions.java classes to support quiz functionality
## 11/10/19
* Added Learn.java class for learning component and implemented basic GUI features
## 09/10/19 - Group Meeting
* Discussed new features to add to the application 
* Designated new tasks (I was assigned the learning component)
* Brainstormed a design for the GUI with Jacinta. We decided on a simple quiz design with a start screen, which would move on to show a video and 4-5 answer toggle buttons below it, and question numbers on the side.
## 29/09/19
* Made Javadoc comments on Create.java and Popup.java
## 28/09/19 - Group Meeting
* Fixed merge conflicts
* Fixed Overwrite button
* Cleaned up file structure
* Fixed bugs associated with spaces in input
## 27/09/19
* Added audio playing functionality when double-clicking audio in list view
* Added video creation and video/audio combining to Combine method
* Fixed GUI bug
## 25/09/19 - Group Meeting
* Removed extra festival voices and replaced with espeak due to the 'no file' rule and issues with unknown words
* Changed creation tab in GUI by moving preview pop up features into the main tab (text area, voice selection, buttons)
* Added a slider for picture input
## 24/09/19
* Pulled from Tushar's branch to work on changing voice on preview audio
* Added combo box to preview pop-up to allow voice selection
* Added the ability for preview audio to play according to the chosen voice
* Fixed text generation in preview area (the first letters of the last couple of lines were missing)
* Changed the formatting of buttons at the bottom of the preview pop-up
## 23/09/19
* Reading up about festival and testing ways of changing voice
## 22/09/19 - Group Meeting
* Progress thus far merged onto the master branch
* Dealt with merge conflicts
* Each person assigned app features to work on (I was assigned changing voice settings and creating audio files)
## 21/09/19
* Changed the wikit text processing in Create.java class
## 11/09/19 - Group Meeting
* Decided as a group to use Jacinta's Assignment 2 as a base for Assignment 3
* Each person assigned features to work on in preparation for implementing the Assignment 3 features (I was assigned changing the file processing method for wikit text)
