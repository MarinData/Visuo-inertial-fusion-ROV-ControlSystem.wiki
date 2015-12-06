### Optical flow
- a good introduction:  https://www.youtube.com/watch?v=5VyLAH8BhF8

### Equation for optical flow --> by Horn&Shnuk 
* In matlab: opticalFlowHS()

f(x,y,t) = f(x+dx,y+dy,t+dt)

Taylor series gives

f(x,y,t) = f(x,y,t) + (df/dx)dx + (df/dy)dy + (df/dt)dt

Setting f(x,y,t) = 0 gives

(f_x)dx + (f_y)dy + (f_t)dt = 0

Dividing everything by dt gives:   

(f_x)u + (f_y)v + f_t = 0 

Gives the equation of straight line when dividing everything by f_Y and reorder  
v = -(f_x/f_y)*u -(f_t/f_y)

![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/opticalFlowGraph.png)

From the graph   
* d = normal flow --> d = f_t/(sqrt(f_x^2 +f_y^2))
* p = parallel flow

![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/brightness%26smothnes.png)

![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/brightnes_smothnes_eq_zero.png)

Then we have the la'placian

![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/laplacian.png)

We make it discrete    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/discreteLaplacian.png)
* u_av the pixel up + down + left + right then divide this by 1/4   

Then solve the equations using variational calculus
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/cec59f638e88ad575677a8f242cff6614ee6441e/wiki_images/solveLaplacianMask.png)   

The variables P and D  
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/cec59f638e88ad575677a8f242cff6614ee6441e/wiki_images/P_D_values_discreteLaplacian.png) 


### Laplacian mask --> to get a f_x, f_y, f_t

* take the average of the 4 neighbors --> neighbor*(1/4)   
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/laPlacianMask.png)
* Add the responses    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/laplacianResponse.png)





### Derivative masks(Roberts) --> to get a f_x, f_y, f_t
* take the derivative in x direction in image 1 and image 2 ---> add the responses to calculate the difference    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/f_xDerivativeMask.png)

* take the derivative in y direction in image 1 and image 2 ---> add the responses to calculate the difference    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/f_yDerivativeMask.png)

* take the derivative in time in image 1 and image 2 ---> add the responses to calculate the difference     
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/f_tDerivativeMask.png) 

