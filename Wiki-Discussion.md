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