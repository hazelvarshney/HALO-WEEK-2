# WEEK 2

# FLIGHT CONTROLLER ARCHITECTURE

Flight controller hardware: Physical electronic board connecting different sensors, processors, etc.\
Flight controller software: Processes sensor information, makes decisions, and then sends commands to the actuators.



An autopilot runs a continuous loop in order to figure out where the drone is, where it should go next, and adjust the motors or control surfaces accordingly so it gets the job done without any human intervention.

## ArduPilot and PX4

Open-source flight controller autopilot software, with multirotor and fixed-wing aircraft support.\
They process sensor data\
maintain aircraft stability\
control motors and actuators

## Flight Modes:

1. Stabilize - Pilot controls the movement, software maintains orientation once sticks are centered.
2. Altitude Hold - Software automatically maintains altitude using a barometer, while the pilot controls the horizontal movement.
3. Loiter - Maintains position/altitude using GPS.
4. Auto - Executes a preprogrammed waypoint plan.
5. Guided - Not preprogrammed, flight commands are sent in real time by an external controller.

## Sensor Inputs:

1. Accelerometer - Measures linear acceleration along all 3 axes.\
   Used for movement and orientation.
2. Gyroscope - Measures the rate of rotation around the three axes.\
   These 3 axes include the roll, pitch and yaw axes.
3. Barometer - Measures atmospheric pressure in order to estimate altitude.\
   This helps maintain a consistent flight height.
4. GPS - Provides latitude and longitude, ground speed and direction.
5. Magnetometer - Measures Earth's magnetic field to determine heading (basically a compass).

## Control Processing:

1. State Estimation - An Extended Kalman Filter fuses all the data from the sensors to give the drone's exact location, tilt angles and velocity.
2. Cascaded PID Controllers - Compares the desired state with the actual state and calculates error corrections accordingly.

## Actuator Outputs:

1. ESCs - Receive signals from the flight controller, and regulate the power to spin each motor at the required RPM.
2. Servos - Receive signals from the flight controller to move physical surfaces such as ailerons or tilt rotors.
3. BLDC Motors - Generate thrust.

\<img width="1600" height="1097" alt="architecture" src="[https://github.com/user-attachments/assets/70812030-883a-4789-ab8a-e075a5903c24](https://github.com/user-attachments/assets/70812030-883a-4789-ab8a-e075a5903c24)" />

# Pixhawk-based Flight Controller:

Pixhawk is a small computer board inside the aircraft, which runs autopilot software like PX4 or ArduPilot.



It houses all the sensors, as well as the microcontroller chip that runs the PX4 software.



It combines IMU, GPS, barometer and other sensor measurements to estimate the UAV's position, velocity and orientation.



Pixhawk uses MAVLink (Micro Air Vehicle Link) for communication between the UAV and the ground station.\
It enables the transmission of telemetry data such as GPS position, altitude, battery status, flight mode etc.\
It is also used for sending commands.

## Sensor Fusion:

Combining measurements from multiple sensors to produce a much better estimate of the aircraft's state.

# Kalman Filter

It is an algorithm that combines data from multiple sensors and makes the best possible estimate when your sensors are subject to some kind of noise or disturbance.\
It combines sensor measurements with predictions of how an aircraft is supposed to move.



Let's say our GPS has a poor signal, but our barometer works fine, the Kalman filter gives higher importance to the barometer's readings.\
Suppose the barometer has some noise, but the filter's predictions are reliable, then more weight is given to the prediction.\
If the prediction is unreliable and the barometer is more accurate, higher importance is given to the barometer readings.

# Complementary Filter

It combines two sensors - accelerometer and gyroscope.\
The filter combines both readings, giving more importance to the gyroscope for short-term changes and the accelerometer for long-term correction.



\<img width="1280" height="715" alt="ekf" src="[https://github.com/user-attachments/assets/8ffc5031-49f3-424b-a139-0c20ab78e37b](https://github.com/user-attachments/assets/8ffc5031-49f3-424b-a139-0c20ab78e37b)" />

# PID Control and MAVLink

PID stands for Proportional Integral Derivative. It keeps comparing the desired state values with the actual values and calculates the corrections required.

## Proportional gain (Kp) :

Current error, a large error produces a larger correction and a small error produces a small correction. Too much causes instability.

## Integral gain (Ki) :

Accumulates error over time, eliminates persistent errors such as constant headwind. Too much might lead to integral windup.

## Derivative gain (Kd) :

It checks the rate of change of correction. Let's say our drone is about to reach the destination. P and I keep going, but D slows it down so it doesn't overshoot and fly past the target.

## Open loop vs Closed loop

Open-loop generates an output without checking for any errors. It does not check if the desired result was achieved.\
Closed-loop, on the other hand, generates an output after checking sensor feedback in order to compare the desired output with the actual output.

# MAVLink

MAVLink stands for Micro Air Vehicle Link. It is used for exchanging messages between the UAV and the Ground Control Station.

## MAVLink Messages:

1. HEARTBEAT - Checks if the system is active and identifies its state.
2. ATTITUDE - Reports roll, pitch and yaw angles. It also gives us angular velocities.
3. ALTITUDE - Reports altitude information, including different altitude estimates.
4. GLOBAL_POSITION_INT - Reports global position and altitude information.
5. BATTERY_STATUS - Reports battery-related information.
6. GPS_RAW_INT - Reports raw GPS information.

Commands are sent to the UAV to perform a particular action. These include:

1. Arming and disarming a drone.
2. Changing flight modes.
3. Initiating a return to launch sequence.

The flight controller sends an ACK back to the ground station indicating whether the command was accepted or rejected.

# PID Simulation

On increasing Kp, for a larger error, a larger correction is applied, and as the error gets smaller, the correction gets smaller.\
\<img width="1920" height="774" alt="Screenshot (413)" src="[https://github.com/user-attachments/assets/031020ce-3552-4fab-b311-8a6efe1633f6](https://github.com/user-attachments/assets/031020ce-3552-4fab-b311-8a6efe1633f6)" />



There is still some constant error, so increasing Ki gradually increases the correction.\
\<img width="1920" height="798" alt="Screenshot (415)" src="[https://github.com/user-attachments/assets/2869547e-5228-459c-b110-f8883841ef04](https://github.com/user-attachments/assets/2869547e-5228-459c-b110-f8883841ef04)" />



Increasing Kd will recognize any rapid change and provide some sort of damping to prevent overshooting.

# Waypoint Mission in SITL

## Custom Waypoint 1 :

[https://github.com/user-attachments/assets/f3476fd7-6acd-4f8e-8ac9-bfacd3965df0](https://github.com/user-attachments/assets/f3476fd7-6acd-4f8e-8ac9-bfacd3965df0)

## Custom Waypoint 2 :

[https://github.com/user-attachments/assets/6b936d29-e8da-4faa-95e4-2a25e13da1bf](https://github.com/user-attachments/assets/6b936d29-e8da-4faa-95e4-2a25e13da1bf)



While hovering, the VTOL uses its 4 vertical motors to generate lift, similar to a normal quadcopter.\
During fixed-wing flight, the VTOL moves forward using its propulsion motor, with the wings providing aerodynamic lift.



A multirotor moves using changes in its propeller thrust, while a VTOL moves further by transitioning into a fixed-wing state.



The propellers provide both lift and thrust, while in a VTOL, wings provide lift and forward motors provide the thrust.

## Flight Log Parameters

\<img width="682" height="394" alt="Screenshot (428)" src="[https://github.com/user-attachments/assets/a9cf9613-f708-4752-ab3f-d982fc54c8e3](https://github.com/user-attachments/assets/a9cf9613-f708-4752-ab3f-d982fc54c8e3)" />

1. Altitude: It tells us how high our aircraft is flying.
2. GroundSpeed: How fast our aircraft is moving.
3. DisttoMAV: How far our aircraft is from its target.
4. Yaw: Horizontal orientation of our aircraft, i.e. which way our aircraft is facing.
