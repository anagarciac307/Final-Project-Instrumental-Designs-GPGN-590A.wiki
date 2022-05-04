Welcome to the Final-Project-Instrumental-Designs-GPGN-590A wiki!

Accelerometer Array

An accelerometer array was built with Arduino to:
* compare signal outputs with Distributed Acoustic Sensing (DAS) data
* validate signal for detection of damages in infrastructures like pipelines or bridges
* use accelerometers data to process DAS data


These two methods are compared as both are capable of detecting acoustic vibrations through a medium. The main difference are:
Accelerometers are point sensors while DAS uses a distributed channel


![image](https://user-images.githubusercontent.com/44856601/166820475-520c5003-7a74-4c0b-8494-6eeddc5cab40.png)


![image](https://user-images.githubusercontent.com/44856601/166820499-a05d37a4-8695-4675-82cc-1ed6deba3aea.png)



Materials needed:

Main Station
* Arduino Uno
* ADS115
* LIS3DH 
* Jumper cables 
* Breadboard

Remote Station
* Arduino Mega 2560 comaptable with SD shield
* SD shield
* LCD screen 3.5" TFT
* LIS3DH 
* Jumper cables 
* Breadboard
* SD card

The ADS 115 is used to amplify, improve and covert analog to digital with a 16-bot precission. 

![image](https://user-images.githubusercontent.com/44856601/166824823-c21f27c3-ac4d-4d1e-8f61-f631902aea6f.jpeg)


The LIS3DH accelerometer is used as it provides 3 axis measurements x, y and z directions and a sensitivity range of 2g/4g/8g/12g with frequency range from 1Hz to 5Kz.

![image](https://user-images.githubusercontent.com/44856601/166824803-c592259a-2210-40f5-ab1e-23a3e7239568.png)








