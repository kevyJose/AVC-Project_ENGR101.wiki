# Welcome to the AVC-Project_ENGR101 wiki!

**_JUST KEEP THE TEAM UPDATED WITH WHAT'S HAPPENING (QUESITONS/ISSUES/DOUBTS/PROGRESS)_**

**9/06 Kevin UPDATE: Begun developing the white pixel detector** <br />
Facing some issues currently:
* The takepicture() function is not taking a picture of what we're expecting it to take...
* This is causing problems with the robot's movements and white pixel detection
* Robot randomly reverses when it shouldn't
* Arthur is having a look at the code..will get back to us


**11/06/2020 -struwichri : Added the basic core code you asked for.** <br />
Just did this purely to test if my middle white line function is working, i recommend we improve on it. The basic core works and reaches the flag but i have tested it an in some cases it does not reach the flag mainly on corners, we should therefore add functions that handle turning even if it is just core would be nice for it to turn right and left on the white line and not skip over the corner. 

**12/06/2020 -Lee : Added the ability for the robot to turn around when it hits a dead end.** <br />
I added the code so that the robot turns around when it hits a dead end. It is not perfect and could be improved but it is something to work off of. I tested it on the first intersection of the completion and it works for that. The code that I added it to was the code from the struwichri-patch-1 branch.


**12/06 -Daniel: Motor adjustments for core + completion level mazes in working state**  
-Added revision of the code can complete the CORE and COMPLETION level maps - follows line far more closely than the initial version due to changing where the white pixels are being detected in the robot camera view. being 10 pixels rather than 50 pixels which was causing the bot to go far off cutting corners.
-Fixes divide by zero issue that was crashing the bot occasionally when no white pixels were detected, and grants the power to turn around when no pixels are detected instead. (although this could be merged with Lee's reverse code section)  
-The management of the stopping of the program is a bit messy with the run flaf - might change back to while(1) rather than true, was just an easy way to check if my flag would work - could easily be replaced by a break command instead if that is desirable.  
-Numbers and method still need some tinkering to get it into a solid state - but this is a base that works at least.  

**13/06 -Kevin: ISSUES were found and FIXED. Testing and Running issues** <br />
So basically...when Daniel released his patch of code on Friday, I ran it and tested it on my system but unfortunately the program wasn't working as expected for me. ISSUE: the robot wouldn't follow or pay attention to white line...it just kept moving in the same direction All other members were able to run it fine but mine was causing issues. We tried troubleshooting with various methods and nothing really worked. The next day (Saturday), I did a re-installation of Geany and MingW and tried testing the program again. It finally worked! So...it looks like I must've had some incompatible version of mingw or SFML.

**13/06 -Kevin: CHALLENGE planning and discussion.** <br />
Everyone is ready so we spend Saturday evening planning for CHALLENGE code. ALSO...begin a little bit of development... 

**14/06 -Kevin: FURTHER planning for Challenge**<br />
My plan is...we could split the tasks and then work in pairs, so...
- Christian and Kevin: will do the user interface / following red wall 
- Daniel and Lee: will do keeping robot at centre / refinement / testing

**13/06 -Christian: Discovered a potential issue with robot approaching intersection** <br />
- Discovered that robot will return to start position if the robot reaches an intersection where you can go left or forward.
- Came up with a solution to the intersection, by having the robot store an array white pixels of a column, not a row.
- If the column has white pixels it would know it can turn left, but will also see if it can go forward, thus deciding to go left or forward. 
- It is recommended forcing it to stay forward in such a circumstance so that the robot always turns right and eventually reach the end of the maze.
- Will bring this up in the next meeting so we can add this to the code, even though the maze will remain the same it would be nice to have rigid fail-safe program. 

---------------------------------------------------------------------------------------------------------------------

**15/06 -Lee: Write up on testing I did for the robot on core and completion maps** <br />
I tested three different things.
1) Speed of the robot
2) How far away the check for the white line is from the robot
3) The speed of the robot turning around when it hits a dead end

Turning speed
For this I decided to increase the speed that the robot would turn around at when it hits a dead end to see what would happen. With the original value which was (400/3) the robot would stop in place and turn around without actually moving. When I increased the 400 value it did turn around faster but it also didn’t stay in place. This is not the biggest problem but having the robot veare off the course while it is trying to turn is not ideal. The highest value I tried that still allowed the robot to complete the course was 600/3. The thing about this is that it is not that much faster and it is not worth the increased risk that comes with the robot vering of the course. Another thing to mention is that if I changed the speed that the robot drove at and made it faster then the robot would veare of the track when it hit a dead end. It’s not too bad but is something that we should look at if we want to change the speed the bot runs at.

Main points.
- Increasing speed of turning means the robot veers of track a bit before seeing the line again.
- The slight increase in speed is not really worth the  increased risk that comes with the robot veering of the course
- Increasing speed the robot drove at also made the robot veer of the line a little but not as badly as when the turning speed was increased.

Speed
For both the core and challenge maps the robot was not able to complete the maze when I increased the speed to 40. It would at certain corners lose the line and end up going back the wrong way up the line. 30 did work but it is not that much faster than 20 which is what the speed was originally. All this was tested with the detection distance set to 90.

Points
- Max speed I tried that worked was 30

Detection distance
The code was originally at 90. I tried lowering it and it made it so that the robot did not follow the line as closely as it did when it was at 90. I then tried increasing it to 100 but that did not work like I expected. The robot was driving like it was set to a much lower detection distance. So I tested the distance at 99 and it stuck to the line very closely.

Points
- Increasing the number brings the point at which the robot detects the line closer and means that the robot sticks to the line closer up to a max of 99.

Speed and Detection distance
- These two variables are very closely linked because if you increase the speed then the point of detection needs to be further from the robot for it to still work and vise versa the slower the robot goes the closer the point of detection can be.
- I think at the moment the balance between speed and detection distance is good. The speed is not unbearably slow but is not too fast that the robot has to massively cut corners to follow the line.

---------------------------------------------------------------------------------------------------------------------
**15/06 Kevin/Christian UPDATE: Challenge development - following the red wall** <br />
We discussed how we could follow the red wall effectively. Possible route options for the robot. Possible issues to consider...when the path becomes too broad, it'll be harder to detect red walls because too wide for the camera frame. Possible solution: do a forced right-turn whenever red wall detected only in front (eventually robot reaches end).

Decided to split the camera frame into 3 regions: LEFT, RIGHT, FRONT. Helps to determine WHEN and HOW to turn the robot. Use 1s to represent red pixels / use 0s to represent non-red pixels. When...we detect 1s on one side and 0s on other side of frame...we know that we should turn soon!

DECIDED TO SET UP THE CAMERA WITH THREE DETECTION REGIONS...SO WE CAN DEAL WITH THE DEAD-END AND OTHER ISSUES, NEAR END OF THE COURSE!  

**15/06 -Daniel: Core + Completion refinement: Intersection pathway selection changes**      
Created a pull request with a new method that addresses the intersection issues as noted on 13/06 (Discovered a potential issue with robot approaching intersection)  

Will make the robot try the rightmost pathway option - prioritizing the right or straight path of an intersection it approaches dependent on what is present allowing for each path to be checked in turn until correct one is chosen.  
Does this by creating small regions it is checking around the current line being followed that will find white pixels and determine if there are multiple path options to take. If there is a right option it will take it first, if a straight and left it will take the straight, otherwise it will take the left option. This method allows every fork to be checked increasing the change the robot will follow the maze correctly.  

This visual representation shows the scanning regions relative to the normal bot scanning.  
![](https://cdn.discordapp.com/attachments/558053243884797975/721953362081218580/Capture.PNG)

-----------------------------------------------------------------------------------------------------------------------


**16/06 -Kevin: Wall detection issues for CHALLENGE**<br />
We had the foundation of the system for CHALLENGE set up. The three regions were set up: left, right, top. Booleans and statements were set up to determine when to turn and how to turn the robot. We faced issues in the testing though….the robot wasn't stopping when expected...wasn't turning as expected.<br />
We did lots of troubleshooting and ideas to fix the issues for the robot's turning and the detection of the red wall at different stages of the course. Robot's side detection is still not working properly: the right and left walls aren't being detected propery. **We are considering a complete re-structure of the CHALLENGE code. Let's think about this!**

**18/06 -Kevin: CHALLENGE restructure**<br />
Decision made to restructure the CHALLENGE to Arthur's suggested method. Development has been made to redo the CHALLENGE code. In progress... We've got a more reliable system which maintains the robot parallel to the left-wall and centred. LESHGO!

**18/06-Christian: CHALLENGE partly complete**<br />
Recoded the entire challenge. Robot now follows left wall parrallel to the middle of the screen and turns right smoothly when it reaches the front wall, by measuring how far away the robot is from the wall. Check out the comments for more details. I handed it over to Daniel and Lee to handle the turning left when there is no left wall and u-turn function etc.
Note that some of fixes are not this patch (Struwichri-patch-03) and the main method is tooooooo big but we can just polish that tomorrow ;)...

