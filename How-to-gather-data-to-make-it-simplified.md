### Planar surface
* The ROV should look at a planar surface of a checkerboard, as it is easy to detect and can be easily copied by other researchers. 

### Keep the surface stationary
* This simplifies the problem so that the ROV is the only moving object in the calculation   
Therefore:
"This imposes constraints on two degrees of freedom in the homography velocity, in particular, those associated with the variation of the remaining 6 DOF in the homography group velocity depending on the rigid-body velocities of the camera"

***
## ROV motion over checkerboard
We want to gather data from IMU as it moves. And we wish to compare this data with the images that are taken.
The images should be taken 0.5 hertz(1/s).   
If there is time we also want to try to take images at the same rate as the IMU gets updated. So that we have data that can be used to "Prove" that it works. Even tho the image processing will take maybe 0.5hertz. 

### Forward   
- move slowly over the checkerboard 

### Sideways   
- move slowly over the checkerboard
 
### Rotate around it    
- Try to steer the ROV in a 360 degrees around the checkerboard.

***
## Cameras

### Monocular camera

### Stereo camera
***

## Remember to bring
- Camera
- Big checkerboard
- Small checkerboard