# Day-9 (09/06/2018)

* Tried established mavlink connection with pixhawk using Rpi but terminal showed no heartbeat.
* Connected the RC receiver to the Pixhawk using PPM encoder.
* Calibrated the radio  using qgroundcontrol.
* Tested all the motors.
* Pixhawk unable to connect to GCS
* Telemetry times out showing message 'no heartbeat received' or 'unable to connect to port /dev/USB0.

# Day-8 (08/06/2018)

* Calibrated Pixhawk using Joystick.
* Interfaced PixHawk with Rpi 3 using telemetry.
* Flashed APsync to the SD card of Rpi
* Apsync contains libraries like Mavproxy,Mavlink, Cherrypy ,Apweb.
* Received pixhawk data on Rpi 3 using ethernet connection and ssh over the laptop.



# Day-7 (07/06/2018)

* Progress was presented to Prof Kavi Arya.
* Accelerometer and Compass caliberation on QgroundControl was done.
* PixHawk connection to the Drone along with GPS,buzzer,Switch and telemetry was done.
* The Imu data was not published on the topics as rcRoll and rcThrottle was not caliberated
* Installed plugins and mavros extras package for mavros commands

# Day-6 (06/06/2018)

* The RF tags were setup in the lab.
* Localisation of the tag can be done using Decawave App
* The motors of the drone were tested using RC transmitter.
* Wiring of the reciever with the autopilot(Pixhawk) was done
* Downloaded Mavros for establishing communication with Pixhawk using MavLink
* The data of the sensors are published on the topics by group name /mavros

# Day-5 (05/06/2018)

* Installed Qgroundcontroller and read about the ground control stations.
* Wiring of pixhawk was done and telemetry was established.
* Setup up PixHawk and checked the buzzer and gps module.
* Read about connection of Transmitter(FS-CT6B) and Reciever(FS-6RB).

# Day-4 (29/05/2018)

* Added bootstrap to the website 
* Developed a UI for the portal.

# Day-3 (28/05/2018)

* Read the documentation of the graphing libraries in javascript like plotly.js and chart.js
* Plotted the graph of the recieved data along with the timestamp.
* Plotted the real time graph using the chart-js streaming plugin.
* The sensor readings can now be observed at the server

# Day-2 (26/05/2018)
Implementation

* Established a server using rosbridge suite 
* Connected the server to front end using the roslibjs library.
* The server is now recieving data from the ardrone in Gazebo.
* Added the navigation control buttons.

# Day-1 (25/05/2018)
Reading

* Rosbridge suite-It creates a server(default port:9090) via which all Ros topics can be accessed.
* Roslibjs-A js library to link Ros and webpage providing all Ros functionalities to the client side
* Read the PlutoX APIs
* Read about the hector plugins and all sensors avaiable in Gazebo for simulation