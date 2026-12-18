# ROS package for control the laser on Raspberry Pi

This ROS package implements a ROS Action Server, which uses the `LaserModul.action` Action Message. The laser control module is responsible for turning the laser on and off. The Action Message goal of the `LaserModul.action` is the follow:
- `bool on` - boolean variable to turn on/off the laser

This Message has empty result.
 
The **laser_modul.launch** file is located in **launch** folder. It defines and launches the `laser_modul` ROS node. This node can control the line laser on the Raspberry Pi.

The **LaserModulServer.py** in the **scripts** folder implements the expected functionality.

## Acknowledgement
The development of this software carried out between 2021 and August 2024 was implemented within project no. 2019-1.3.1-KK-2019-00007 (Cyber-Medical Competence Centre, KIKOK), with the support provided from the National Research, Development and Innovation Fund of Hungary, financed under the 2019-1.3.1-KK funding scheme.
