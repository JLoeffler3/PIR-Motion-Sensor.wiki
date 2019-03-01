Welcome to the PIR-Motion-Sensor wiki!


Here is a video demo of the PIR sensor:
[Video](https://youtu.be/AG5GKQZ8E1Q)

### What is it?
A PIR Sensor, or Passive Infrared Sensor is used to detect motion in a room through the use of an infrared sensor.

### How does it work?
The sensor contains two small bits that are sensitive to infrared radiation, and as those pick up changes in the radiation, they compare to each other. If they have a difference in their measurements, they read it as motion, and output a signal stating such, such as a HIGH signal with this code and Arduino. In order to cover more than just the area just in front of the lenses, a Fresnel Lense is placed in front of it, which is a dome covered in many faces, allowing the detectors to work in multiple directions, much like how a prism will split apart light from a singular beam.

### What can we do with it?
The sensor gives out two distinct signals, one when it is detecting movement, and one when it is not. This can be used to trigger some type of action when one of those states is true, or when a change in state is detected. In this example code, a light is turned on when the sensor detects movement.

### Circuit Diagram
Here is the circuit diagram for the circuit used within the code.
![Circuit Diagram](https://imgur.com/a/4NATLwo)