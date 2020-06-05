Welcome to the AVC-Project_ENGR101 wiki!

Week 1
* Core - following the line 
* Completion - includes obstacles and dead-ends, 90-deg corners
* Challenge - more of a maze structure...stay between the walls...corridor shape

NEED TO THINK ABOUT DISTRIBUTING THE DEVELOPMENT TASKS AROUND!





Week 2

Core Code Tasks:
* Scanning for white pixels
* Make sure the robot stays on the course of the white line, by maintaining the white line in center of camera frame
* Function for changing direction in order to maintain white line in middle
* When robot loses sight of the white line...reverse...find the course again
*Possible Functions to be called per frame capture:  
1.   *Test if white line is present in the frame.  
     >>Calculate the location of white pixels of the line  
     >>Has a buffer for white line color if not exactly white (255,255,255).  
2.   *Test if the white line is in the middle of the frame.  
     >>Calculate for the white line being in the middle of the frame.  
3.   *Change the direction of robot (move a little left or right) if not in the middle of the frame.  
     >>Adjust the speed of motors respectively.  
4.   *Reverse the robot if the line is not present until line is found again.  
     >>Adjust the speed in a negative direction.  
  
                     //just add more or edit my functions if there are mistakes or some missing! :)

Completion Code Tasks:
* Similar to the CORE
* more functionality
* make a function to allow 90-deg turns
* FIND OUT WHETHER WE ARE MAKING IT TO FIT THIS PARTICULAR COURSE (OR MORE ROBUST)


Week 3


Week 4