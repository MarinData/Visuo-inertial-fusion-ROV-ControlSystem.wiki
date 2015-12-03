### We need to approximate the ROV angle, to estimate its attitude

Good intro to concept:
- https://www.youtube.com/watch?v=6iSl4WL1PkI&list=PLR3c0t83cVzS4MJwSeLSr46slVCcDfc52&index=37

#IMU
In the IMU there is a Magnetometer, Accelerometer & Gyroscope

## Accelerometer
* Measures Force/Mass
* Measure magnitude of gravity
* Inclinometer
* Small angle (sin(theta)) approximations

### Why not use Accelorometer to approximate angle?

## Gyroscope
* Measures speed of rotation --> time derivative of the rotation theta
* To get angle ---> Integrate( the speed of rotation[degrees/second])
* Reads "0" when stationary. Its value > 0 when positive spinning, value < 0 when negative spinning.


### Why not use Gyroscope to approximate angle?
- Gyroscopes drift from bad inertial conditions
- Error adds up ---> Noise from system constantly Integrates into angle reading 