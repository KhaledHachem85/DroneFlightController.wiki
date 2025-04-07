This flight controller consists of multiple classes written for very specific hardware. The purpose of this project is not necessarily improving and refining itself into a very advanced flight controller. I have no intention of making the controller more advanced than it already is. The current "performance" of this controller is educational level, meaning that you can fly a drone with it, it will be precise, it will be balanced, it will be responsive, and it will not randomly crash or suddenly go crazy (No guarantees - just my experience), but it is not as precise as something with and EKF filter.

The altitude hold mode is not finished, if you're feeling brave you can give it a shot.

IMU class: 
The IMU class is written specifically for the MPU6500, it could probably work with other MPU or ICM modules, but the addresses and register values need to be changed.
The IMU needs to be constantly updated in the void loop to work, it has getters for gyro and attitude data.
MotorMixer class:
This class will handle giving power to the motors, it is configured for 6 motors, 4 motor support will become a thing eventually, but it is not my priority right now, although it should take around 10 minutes to add it if you wish.
The class has an update function to recieve new PID values.
Controller class: 
It is a generic PID class. use update to pass values.
RX class:
written for FlySky fs ia6. Will provide RX readings once the class constructor is called. Don't forget to bind the RX to the TX.
AltitudeSensor class:
The original implementation by Joop Brokking, I just added his code to a class. It is written for MS5611 sensor.

The ino file is the "main" file here, it also works as an example on how to use the controller. The integration of vertical speed is something extra, it is not finished yet and I suggest being careful with using it.