### Algorithm


![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/3x3EqOpticlflow.png)

Gives the equation   
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/3x3Symbolicaly.png)
Can be written as
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/VariablesIneq3x3.png)
sinse A is 2x9 matrix, we can't take the inverse to get u. But we can use the psudoinverse to be able to get u alone on the left hand side.   
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/PseudoInverse.png)

### Least squares fit

Minimizing the errors    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/leasSqueresFit.png)

Solving    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/solvingLeassquere1.png)    
The f_x and f_y respectivly is multiplied in the parenthesis and rearranged    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/solvingLeassquere2.png)
It can be written as     
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/ExpresioSolveLeastsquere.png)
The left hans side of expression is now a 2x2 matrix, and we cna invert it to get U and V alone. 
Then inversion:   
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/2by2InversionLeassquere.png)   
The inversion looks like this written out    
![](https://github.com/MarinData/Visuo-inertial-fusion-ROV-ControlSystem/blob/master/wiki_images/2by2WrittenOut.png )
