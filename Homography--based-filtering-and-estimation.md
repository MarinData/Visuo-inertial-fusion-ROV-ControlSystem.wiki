
### Homography
A mapping between two images of a planer scene P.

Use openCV libary and this method:    
- http://docs.opencv.org/2.4/doc/tutorials/features2d/feature_homography/feature_homography.html#feature-homography

### Corkes Sequence
* Image patch tracking 

### Camera moving with rigid-body motion
Develop:   
* Nonlinear filter for the image homography sequence using velocity meassurments from the rigid-body motion.   

We allready have information from other sensors:
* Angular velocity can be read from gyroscope in the IMU
*  DVL and pressure sensor data can gives us the height above ground
*

### Workflow in python using OpenCv library

- Call "goodFeaturesToTrack" to find initial features(the chekerboard)
- Call "calcOpticalFlowPyrLK" to track the movement of feature points
- Call "findHomography" to find how the points in image A moved to image B
- Call "perspectiveTransform" to move points based on the homography
- Call "solvePnPRansac" to find the rotation matrix and translation vector

### Factors to think about
-  frame rate can effect the between images.(maybe find a relationship between "IMU speed" and frame rate) 
