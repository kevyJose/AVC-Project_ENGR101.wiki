Welcome to the AVC-Project_ENGR101 wiki!

CORE Functions
*Possible Functions to be called per frame capture:  
1.   *Kevin - Check if white line is present in frame (scan white pixels).  
     >>Calculate the location of white pixels of the line  
     >>Has a buffer (allows 250) for white line color if not exactly white (255,255,255).  
2.   *Christian - Check if the white line is in the middle of the frame.  
     >>Find the current position of the middle white pixel Calculate for the white line being in the middle of the frame.
     >>Then make calculations to compare the middle pixel position to the centre of the array.     
3.   *Daniel - Change the direction of robot (move a little left or right) if white pix. not in the middle of the frame.  
     >>Adjust the speed of motors respectively.
     >>maintain white line in centre of frame
4.   *Lee - Reverse the robot if the line is not present until line is found again.  
     >>Adjust the speed in a negative direction.

Completion Code Tasks:
* Similar to the CORE
* more functionality
* make a function to allow 90-deg turns
* FIND OUT WHETHER WE ARE MAKING IT TO FIT THIS PARTICULAR COURSE (OR MORE ROBUST) <br />

Challenge Code Tasks:
* User Interface - 2 possible routes: Core/Comp or Challenge (challenge has no white line)
* Guiding robot through corridor - follow the left-side wall to guide robot to the finish
* Although it's following one wall...keep robot at centre of corridor
* Being aware that corridor changes width at certain point - maintain robot at centre of corridor (or at least away from the walls)

PENDING: add the U-turn functions to deal with rest of course

