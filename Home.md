Welcome to the L4_Project wiki!

In this wiki I will be logging data regarding the development of the product and of the dissertation.

Timeline to organize and keep in mind the progress necessary for the project. 

# Project description
This project consists in developing an Audio-based AR interface that users will be able to use via the Bose Frames. 

These are, to put it simply, a set of headphones mounted onto sunglasses. They have speakers and a microphone. The sunglasses also have a motion sensor comprised of an accelerometer, gyroscope, and a magnetometer. 

I will be using them to develop novel ways to display output and input.

## Project bidding description
"The project will use the Bose Frames (https://www.bose.co.uk/en_gb/products/frames/bose-frames-alto.html) and their API which give high quality audio feedback from speakers built in to the arms of the sunglasses. We can provide 3D audio to wearers of the glasses to simulate sounds from coming from all around them.

The aim of the project will be to use the capabilities of the glasses to create an 'audio augmented reality' where we augment sound from the environment with audio feedback from a phone linked to the glasses (like you would add visual feedback in regular augmented reality). This could be presenting information through when a user is in a particular location, navigation info, or could even augment environmental sounds such as increasing the number of bird sounds to indicate more messages are waiting.

the project will give you experience of audio interface design, augmented reality and usability evaluations (as we will need to test what we build to see if it works)."

# Semester 1 Timeline [TO REVIEW]: 
### W1 Monday 20 September 9:00: Projects bidding begin
### W1 Wednesday 22 September 17:00: Projects bidding ends 
* W3 Friday 8 October: literature review
* W4 Friday 15 October: sketching possible UI input and output methods 
* W5 Friday 22 October: sketching possible hierarchical structures of the menu  
* W6 Friday 29 October: figure out ray casting with head tracking with Frames
* W7 Friday 5 November: implement head-tracking-based menu/menu-item prototype(s)
* W8 Friday 12 November: implement dialogue-agent-based menu/menu-item prototype
* W9 Friday 19 November: implement head-tracking-based UI prototype
* W10 Friday 26 November: implement dialogue-agent-based UI prototype
* W11 Friday 3 December: implement dialogue-agent-based UI prototype
### W12 Monday 6 December 9:00: Project crunch period begins
* W12 -
* W13 -
* W13 Tuesday 7 December 13:00 – 15:00: This session will cover planning for the remainder of the semester, writing your dissertation and evaluating your project.
### W13 Friday 17 December 9:00: Project crunch period ends
---
---

# TODOs:
### Lit Review:
* read the papers given by Steve.

### General product: 
* [DONE] test resonance SDK.
* test the 5.1Mix that the frames supposedly allow

### For Unity-based Head-tracking UI (HTI):
* [DONE] keep track of user gaze. 
* [DONE] make menu items that interact with user gaze.
* [DONE] Develop gesture listener.
* [DONE] Link gesture listener to user gaze.
* [DONE] Allow gesture to have different effects depending on the menu item gazed upon.
* [DONE] Import Resonance.
* [DONE] Link appropriate sound to item selection (button press).
* [DONE] Link appropriate sound to item hovering. 
* [DONE] Get logs to a txt file.
    * [DONE] Make program store logs into a csv file automatically.
* [DONE] Try to get the project onto a phone
    * [DONE] Get audio/scripts to work properly there
    * [DONE] Get logging to work there
        * [DONE] Install ADB and get print logs working
        * [DONE] Get access to Pixel 4 files system 
        * [DONE] Log proper csv files
        * Log name of the layout being used in the title of the file
* [NAH] Try to get a hierarchical menu - MAYBE?
* [DONE] Try to make menu size and menu items positioning dependent to number of menu items
    * [DONE] Spawn a number of items on the scene at Awake() - IMPORTANT - [Video tutorial](https://www.youtube.com/watch?v=gsU7mZv3TtI)
        * [DONE] Figure out the math for the position
        * [DONE] Figure out the math for the size
* [DONE] Get different menu layouts (horizontal, vertical, pie, etc).  - IMPORTANT
* [NAH] Make different scenes, each with a menu layout/whatever IV
* Constant and voluntary recalibration
    * [DONE] Set up a recalibration toggle that re-centers the RotationMatcher's direction to the current one.
    * [NAH] Set up constant recalibration - PROBABLY DIFFICULT - BUT MAYBE? (Could achieve by routinely toggling recalibration)
* [DONE] Program a voice that, after an item has been pressed, tells the user what item to press next - IMPORTANT
    * [DONE] Write the permutated instructions onto a file, so that I know each time what instructions were given to the participant.
* [DONE] Identify the start and finish of the experiment on the logs. 
* [DONE] Add 'start/end of experiment' feedback sounds
* [DONE] Create an empty area in the middle of layouts.
* [DONE] Allow to change layout directly on the app.
* Improve logging:
    * [DONE] Log directional data at each press/(selection?)!
    * [DONE] Log whether the selection was onto the correct item!
    * [DONE] Fix log filenames bug 
    * Test
* [DONE] Add feedback sounds for hovering outside any selectable item
 

### For Experiment
* [DONE] Do study design
* [DONE] Do the ethics stuff
* [DONE: not useful] Check Steve's paper about the planar circular audio-menu and see how he did made users select the objects in his experiment
* Do the questionnaires (SUS, NASA-TLX, Demographics)
    * Write them down
    * Put them on google forms


### For dissertation
* [DONE] Start looking at the template
* [DONE] Sketch first chapter (intro)
* Sketch second chapter (background)

### [NAH] For Head-tracking UI (HTI):
* [DONE] make selectable menu items based on pseudo-cursor position. 
* test/develop orientation-recalibration of the frames
    * If that works try setting up an app/html page on the phone that uses the phone's directional data to recalibrate the frames
    * If that ^ does not work try gesture-activated recalibration of the frames~~ 
