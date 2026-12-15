WEEK 2 - DAY 1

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
1. Accelerometer - Measures linear acceleration.
2. Gyroscope - Measures the rate of rotation around the three axes.
3. Barometer - Measures atmospheric pressure in order to estimate altitude.
4. GPS - Provides latitude and longitude, ground speed and direction.
5. Magnetometer -  Measures Earth's magnetic field to determine heading.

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


