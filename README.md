WEEK 2 

# FLIGHT CONTROLLER ARCHITECTURE 

Flight controller hardware: Physical electronic board connecting different sensors, processors, etc.
Flight controller software: Process sensor information, make decisions, and then send commands to the actuators.

An autopilot runs a continuous loop in order to figure out where the drone is, where it should go next, 
and adjust the motors or control surfaces accordingly so it gets the job done without any human intervention.

## Ardupilot and PX4
Open-source flight controller autopilot software, with multirotor and fixed wing aicraft support.
They process sensor data
maintain aircraft stability
controls motors and actuators

## Flight Modes: 
1. Stabilize - Pilot controls the movement, software maintains orientation once sticks are centered.
2. Altitude Hold -  Software automatically maintains altitude using a barometer, while the pilot controls
                    the horizontal movement.
3. Loiter - Maintains position/altitude using GPS.
4. Auto - Executes a preprogrammed waypoint plan.
5. Guided - Not preprogrammed, flight commands are sent in real time by an external controller.

## Sensor inputs: 
1. Accelerometer - Measures linear acceleration along all the 3 axes.
                   Used for movement and orientation.
2. Gyroscope - Measures the rate of rotation around the three axes.
               These 3 axes include the roll, pitch and yaw axes.
4. Barometer - Measures atmospheric pressure in order to estimate altitude.
               This helps maintain a consistent flight height.
6. GPS - Provides latitude and longitude, ground speed and direction.
7. Magnetometer -  Measures Earth's magnetic field to determine heading (basically a compass).

## Control Processing: 
1. State Estimation - An extended kalman filter fuses all the data from the sensors to give the drone's  
                      exact location, tilt angles and velocity.
2. Cascaded PID Controllers - Compares the desired state with the actual state and calculates error 
                      corrections accordingly.

## Actuator Outputs:
1. ESCs - Receives signals from the flight controller, and regulates the power to spin each motor at 
          the required RPM.
2. Servos - Receive singals from the flight controller to move physical surfaces such as ailerons or
          tilt rotors.
3. BLDC Motors - Generate thrust.

<img width="1600" height="1097" alt="architecture" src="https://github.com/user-attachments/assets/70812030-883a-4789-ab8a-e075a5903c24" />

# Pixhawk-based Flight Controller:
Pixhawk is a small computer board inside the aircraft, which runs autopilot software like PX4 or 
ArduPilot.

It houses all the sensors, as well as the microcontroller chip that runs the PX4 software.

It combines IMU, GPS, barometer and other sensor measurements to estimate the UAV's position, velocity and orientation.

Pixhawk uses MAVLink(Micro Air Vehicle Link) for communication between the UAV and the groundstation.
It enables the transmission of telemetry data such as GPS position, altitude, battery status, flight mode etc.
It is also used for sending commands.

## Sensory Fusion :
Combining measurements from multiple sensors to produce a much better estimate of the aircraft's state.

# Kalman Filter
It is an algorithm that combines data from multiple sensors and makes the best possible estimate for when your sensors are 
subject to some kind of noise or disturbance.
It combines sensor measurements with predictions of how an aircraft is supposed to move.

Let's say our GPS has poor signal, but our barometer works fine, the Kalman filter gives higher importance to the barometer's
readings.
Suppose the barometer has some noise, but the filter's predictions are reliable, then more weight is given to the prediction.
If the prediction is unreliable and the barometer is more accurate, higher importance is given to the barometer readings.

# Complementary Filter
It combines two sensors - accelerometer and gyroscope.
The filter combines both readings, giving more importance to the gyroscope for short term changes and accelerometer for long
term correction.

<img width="1280" height="715" alt="ekf" src="https://github.com/user-attachments/assets/8ffc5031-49f3-424b-a139-0c20ab78e37b" />







