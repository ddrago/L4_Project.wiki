# Notes 
This section is intended to act as a journal of my progress during the project. It contains both problems encountered, solutions found and general thoughts. 

### 10/10/21
Until now and still I can't get to have the Unity Bose Frames SDK work, so instead I am using the source code of this guy online that open sourced his stuff. Now I can access motion sensor data and gesture data. 

### 17/10/21
Attempting to simulate gaze-tracking-controlled mouse cursor. In so far, with 2 hours in, we have a bit of progress. I realized thanks to a paper that we don't need to use the variable "roll" and that there is a handy function to replicate gaze tracking from head tracking. I still have to test it though. 
Furthermore, I am now testing just normal head tracking, in particular with just yaw, and I am using various formulas: 

* gazeX = yaw  //each drastic head movement produces an obviously small change in the cursor position
* gazeX = (yaw + PI)*(windowWidth/(2*PI))  //the 360 degrees head movement is transformed into a movement from the start to the end of the screen width
* gazeX = (yaw + leftViewAngle)*(windowWidth/(rightViewAngle - leftViewAngle)) //A smaller angle view is mapped into a movement from the two extremes of the screen width. 

However, here I encountered a problem! Where the Frames place the 0 degree of yaw does not seem to be consistent! 
More experimenting needs to be conducted to understand if there is a criteria and whether I can somehow manually adjust it just like in the Unity Demo.

Extra problem. Apparently at least the yaw continuously increases over time despite the device not moving at all. 

A new question came to my mind: throughout this time I assumed the ui to be egocentric. But how do we make the UI be smart and know where the body of the user is oriented towards? Because if we do not keep track of that, the egocentric display will either be arbitrarily placed at a random angle from the user's orientation or be surrounding the user, "wrapping" around them. Either option would be rather problematic were the user to use the UI while walking somewhere! How do we solve such an issue? TODO: check whether there are solutions to smartly re-orient the device as the user moves. TODO2: develop a conversational interface in the meanwhile, since this would not rely on user movement/orientation at all. 

### 22/10/21
Meeting with Steve was really helpful. He made me notice how the current prototype and idea I was working on wasn't at all a failure! I assumed that, because you move around the city, having an exocentric/egocentric menu that the user can navigate through with via head-tracking (where the menu is at a fixed distance from the user but at a variable angle) would be useless, as, moving around the city, you also change the direction of your head, making head-tracking inconsistent. However, he argued that the interface might be recalibrated via a gesture, and that the interface might communicate its position to the user via the use of a 3D positioned-sound. If the menu is positioned in a 180 deg range quadrant of the user's 360 space, then the user might hear the menu-locator noise behind them if they were to head in the opposite direction the menu is currently orientate towards. Then, if the user were to act a particular gesture, the menu might reposition itself in front of the user. 
This is a great idea, and it may be realized using Google's [Resonance SDK](https://gamefromscratch.com/hands-on-with-google-resonance-audio/ ). Though I still need to test the latter to see if it works. 

Furthermore, he approved my idea to focus my project on a particular goal: **Develop 3 possible UIs: A Head-tracking-based one, a Conversational Interface-based one and a Gesture-based one. Then, test them and compare them, to highlight the possible advantages of each.**

Finally, he recommended me to focus on both literature review *and* prototype development at the same time, rather than just doing the prototype as I have been. 

### 29/10/21
During the week I have developed a functional HTI where the user can select a different action with a gesture based on the part of the screen they are looking at. This is a significant step forward, and I only have few tasks to complete in order to be able to functionally have a complete prototype. However, this depends on the project I want to tackle. If I want to compare menu types (i.e. HTI, CI, GBI), I need to still complete prototypes of the latter two. 

A meeting today with Steve did make the situation potentially easier however. He told me that I could potentially focus my project on solving the following question: **What is the most appropriate menu item and menu shape for a HTI? How should the menu items of a menu be arranged (Cross, Pie, Half-pie, screen, row, column, etc) to improve UX? How many items can we then fit/how big can items be?**

Either way, now that I have the input of the HTI essentially solved, I need to focus on the output, which involves using the Resonance SDK. 

In the meeting with Steve he also proposed a way to tackle recalibration of the device. In particular, he gave me a Google Pixel 4 android phone with which I can access the phone directional data. With this, Steve suggested, we might be able to understand/infer the current direction of the user without having to rely on the frames! These in fact are already using their sensor data to express the "cursor" through which the user navigates the menu/UI. By using the phone's directional data that way we can have a truly ego-centric UI that does not need to be recalibrated every time the user takes a turn! 
In summary: the frames' directional data would be used as a "Cursor" to navigate menu items with and the phone's directional data would be used to estimate the user's 3D current direction. 

### 12/11/21
For the past weeks I have not been able to do much to be honest. However, I did briefly try to get Resonance to work and that failed. It was weird since it did not seems to be giving me any actual error, it's just that the audio did not play, does not matter the audio output. 
If Resonance does not work I am a bit fucked, since it is my only way that I know of for me to implement 3D audio and/or augmented reality. I did spend a relatively low amount of time though, and only tried on the web rather than on the android apps which it can also synergize with. 
More attempts to come. 

### 30/12/21
Did almost nothing during the exam and coursework season. Only now started to play with Resonance again and currently Web Audio, as I am writing this. I still have not managed to get Resonance to work but Web Audio does indeed make a sound in the webpage! Chrome has a rather annoying (but useful, I guess) rule that it will not start a sound without a user interaction associated to it. So instead I performed this experiment on Mozilla. This is in and of itself is a very good start, as all the effects of Augmented audio I can ultimately just roughly replicate were I not to get Resonance and Unity to work!

### 06/01/22
Have been trying for the past week to get Web Audio to work. I'm not even stuck at the spatialization step, but even just at playing a single tune I get stopped.  I get a cross-origin error when loading my file. This is true for both FireFox and Chrome. Apparently this happens when you try to access local files when on a local C:// page, which is the case. I now have to try to make an actual fucking website which I am not thrilled about, and is going to be its whole own can of worms. This rabbit hole keeps getting deeper and deeper. I just want to play a sound on a webpage. 

### 07/01/22
Took me a while but I did manage to make a localhost webapp on node.js. So now I just have to load the wav file in order to see if I can play sounds and solve the Cross-origin error problem.

Although I still was not able to play an audio file, I can now play a synthetically generated sine wave sound from the web app. This is something at the very least. So far, Unity has failed, Resonance has failed, so now, since web audio has failed too, I am really not sure of what to do. I still have the chance to follow this one Web Audio tutorial on spatialization online but I am backed into a corner really. What do I do if I don't get to work either?

### 14/01/22
Synthesys of the problems I have with using Unity for the Bose_frames_sdk. The main problem is that the demos do not work, nor can I get them to work. In particular, it does not seem to connect to the position and gesture sensors. I am currently trying to edit the Wearable Control object to utilize one of the aforementioned providers as the Editor Default Provider as instructed in the documentation but I am not sure what to modify. 

**During Mark's meeting**: Should keep in mind that there is a significant latency of around 200ms due to the bluetooth that other VR devices would not have. As such it can be optimal to just use the USB connector 

### 04/02/22
Product itself almost completed. Spoken with Steve about the possible question(s) to tackle with the experiment. Depending on the nature of the experiment the product will be different too. In particular, the various options are about the layout of the menu. Depending on what the menu might be for, I might have to create:
* a product that simulates a hierarchical menu, where users would have to go through multiple "levels" to get to a particular item. In this case, a possible question would be about how can the users remember the function of each menu item? I.e. whether an audio TTS feedback might be viable, alongside the question of "what is the best layout?", "what is the best button size?". 
* a product that simulates a music player, i.e. with just 3 or so buttons for play/pause, back, next. The questions here would actually be the same: i.e. "best state feedback?", "best layout?", "best item size?", "is it viable?". I do perceive a certain problem in terms of what task I would make the users do during the experiment. 

### 11/02/22
I can't really find any paper on the actual optimal layout of a head-tracking-based (let alone audio-only) UI. Which I guess that is a literature gap! But considering that I am barely finding anything even considering the layout of such a UI, I feel like my research would be ex-novo.

* About the amount of information to put in the 40-page dissertation: can do many experimental rounds. For example one in which we test the optimal menu layout in a hierarchical tree, another where we instead test optimal button-size/feedback etc. Also there are so many potential IV that can exponentially increase the size of the experiment: standing/moving, outside/inside, 3 possible menu types, 2/3/4/more menu items, speech-audio-feedback/non-speech-feedback, etc!
* About the lack of recent literature: That is definitely something to mention in the literature review/background! Also might be good to try to explain this lack of literature. 
* **Start doing:** 
    * Put some logging software in the prototype! For example, when an experiment starts, log in a text file the total time of task completion, the timestamps of button presses, etc. Investigate on the portability of this experiment. 
    * Ask Mark about how he conducted his experiment in "the Changing Soundscape". Can we not have the project run wireless? If not, is it not possible to run the unity project on a phone? If not, is a laptop in a rucksack the best option? 

For the experiment: we discussed with Steve that after the experiment the users would fill a SUS and a NASA LTX questionnaires, plus a semi-structured interview. 

### 15/02/22
* Got the logging to work but for now just as a text file. Do you reckon it would be easier in the long run to log directly as a csv file? Yes csv file is worth it
* Haven't heard from Mark.  

Be mindful of having too many IVs. Since you don't want your research to be too chaotic. The most important IVs should be Menu Layout and User position. Secondarily item number and size, finally, all the others. 

### 16/02/22 - MEETING
Managed to build and run the project on android and to get bluetooth to work. However, audio that should be played from the scripts never actually starts. Will try to figure out if scripts work at all. UPDATE: seems like scripts in general don't work! Don't know how to further narrow down the bug though. 
Also, have to figure out how logging works on an android device. 
Finally, the damn frames don't work! 

Steve's comments: better to make users do a lot of tasks, than just a few. He mentioned 50. That also means that I have to expand my menu into having a bit more of a depth in its structure, otherwise I won't be able to have much tasks to give the participants. 
He also made me understand I am really fucking late, so I should get an experiment going even next week hopefully. 

Afternoon: identified the problem: the scripts did not run because there was an error with the "Selector.cs" script where it could not find a file path. Evidently, if one error comes up, the script stops working. Now that that is fixed, will look into how I can log the user interactions on the phone. 
Furthermore, the latency seems not indifferent, and might cause a problem for the experiment.

Managed to log text and create a txt file onto the phone, but can't seem to access that file.  

### 23/02/22
In order to be able to access to files from ADB shell, I need to do a whole bunch of stuff. Ideally I would need to do ADB root in order to give access, but ADB root can't work on Pixel 4 if I don't have [Magisk](https://www.youtube.com/watch?v=ASxIafQQoeM). In order to download Magisk, however, I need to boot into a custom recovery. The one ([OrangeFox Recovery](https://www.youtube.com/watch?v=ZJihImpcjFM)) the video suggested does not support Pixel 4, we are are going to install [TWRP](https://www.youtube.com/watch?v=BOfv0F12gSI) instead. 

Afternoon: managed to access the files of the Pixed 4 without having to do all that shit. I just had to go to 'settings > connected devices > USB > Use USB for' and select 'File transfer/Android Auto'.

### 24/02/22
Experimented with menu item size and also made going from a menu item to the other (without void space inbetween) a valid selection change. 
Now I need to be able to make the menu item position and size (and maybe menu layout?) dependent on menu item number. 
**I need to ask Steve if it is fine just having a number of button on the screen and having participants select the right number each time, without having to present a different menu structure (so that the experiment is more generalizable?)**

### 25/02/22
An interesting aspect to evaluate about the menu is how many menu-items should one display at a time vs their size. what is the optimal amount of menu items? What percentage of the screen does one item take up? Similar to [this](https://www.tandfonline.com/doi/abs/10.1080/08874417.2018.1425644) paper about menus in 

### 26/02/22
Managed to get recalibration to work. It works in the same way as in the basic demo, where there is a toggle button that essentially re-centers the rotation matcher to whatever direction it is currently facing.
Next step would be to be able to make it consider the phone's direction it's default center, but I foresee that might be difficult to actually do.
I'll do some early pilot tests and try to see if just doing the experiment in a straight line might work.
Before I do this test I need to modify the sounds in order to give each menu item its own sound.
Created a spawner that, depending on the input quantity integer, spawns a certain number of menu items.

### 27/02/22
Now the spawner instantiates the various objects (in a horizontal layout) with the right sizes and spreading them evenly over a radius. However, now the cursor does not work so much anymore. Will have to figure out why. Turns out it was just a matter of name, since certain sounds would only play if the object selected or pressed had a certain name. Now such a situation is generalized and the objects also now spawn with names that make more sense, such as 'Item1', etc.

Next goal is to create a sound file library for the items that we create and possibly to create the 'voice' as I mentioned in the email to steve. However, first, I should read his paper about the audio-menu spread on a circle around the user.

Also, just realized that if a menu's layout is horizontal or pie, a nod is a good input method, but if we also use a vertical menu layout, surely a double tap or a head shake would be the only usable options. Maybe a good idea would be to change the input method from nod to double tap?

### 28/02/22
Steve's paper about the audio-menu spread on a circle around the user unfortunately does not use a fixed amount of item-selection, but uses a method called 'up-down', which is complicated and varies the amount of tasks each participant has to do. 

Created a enum menu-layout-shape variable for the spawner. Now depending on this variable (modifiable on the unity inspector) the menu is horizontal, vertical or pie. 
Next step is create the voice commands.

### 1/03/22 - MEETING
**ASK STEVE:**
* Nod input gesture in order to select menu items is good for horizontal and pie but of course kind of bad for vertical menu layout. However, double tap on this pair of Bose Frames is kind of unreliable, really. Better to nod or double tap? - will check with a functioning pair of frames tho --> **He says it is ok if the nod gesture isn't perfect, as it is definitely part of the experiment to verify the viability of such a gesture. As long as I mention this stuff on the diss it's fine.**
* info on the email --> **It is fine how I described it on the email. He likes the idea of the audio instructions built in the code. He recommends at least 8 tasks per condition (so 8 times 9 for me, if the conditions I want don't change). Furthermore, he does recommend each menu item to be selected, so a completely random task request would not be good, as the random instructor could just tell the participant to select 'news' 8 times in a row. Instead, we should have all items have to be selected twice, but in a random order.**
* if what I ask on the email is fine, I am not sure about one thing. As the study would be about 4 menu items, I would have 4 noises (news, sport, music, podcasts). Would each turn 'news' be applied to the first item, 'sport' to the second one and so on? Or should I randomize which noise goes on which menu item? --> **He did not give any feedback on whether the sounds should be randomly assigned to the menu items.**

### 6/3/22
Finished creating the voice commands. These are done by means of a Coach object. This object contains the instructions to give to the user at each stage, and randomly permutes them. The command is given after a user presses a menu item, and the coach gives, in order, the permutated instructions, for a total of 8 instructions. After that it lays dormant. 

What I also need to do is to print these permutated instructions onto a file. Furthermore, I should identify the start and finish of the experiment on the logs. The experiment starts when the user first presses any button. The experiment ends when the participant has completed all the instructions. 

I noticed, while testing the product, that if the user hovers onto a menu item just after pressing something, the "Now Press: <item>" might be difficult to hear right. It is possible to understand if something like this happens, as you just need to verify what you just hovered onto and of course the right instruction will be the other noise you heard, but it still could be a confounding factor.