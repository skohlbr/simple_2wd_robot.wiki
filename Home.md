Welcome to the simple_2wd_robot wiki!

# Hardware supported

* Cheap diff drive robot kit ([example at bg.com](https://www.banggood.com/2WD-Smart-Robot-Car-Chassis-KitSpeed-encoder-Battery-Box-Arduino-2-motor-148-p-1146124.html?p=5P27184148096201603R))
* Arduino Uno
* Raspberry PI 2 or 3
   * Optionally PI camera
* Power bank for supplying PI with USB power
* Supported Motor Drivers
   * Motor shields compatible with the Adafruit motor shield V1.2 ([Copy at bg.com](https://www.banggood.com/Motor-Drive-Shield-L293D-for-Arduino-Duemilanove-Mega-UNO-p-72855.html?p=5P27184148096201603R), [Original](https://www.adafruit.com/products/81)). See [controller.cpp in master branch](https://github.com/skohlbr/simple_2wd_robot/blob/master/simple_2wd_control_arduino/firmware/controller.cpp)
   * Motor shields compatible with the Sparkfun Monster Moto shield ([Copy at dx.com](http://www.dx.com/p/monster-moto-shield-for-arduino-red-161274#.Wr6QeHVub9Y), [Copy at dx.com 2](http://www.dx.com/p/30a-high-current-dual-motor-driver-shield-module-full-bridge-driver-for-arduino-418842#.VsBF13UrJec)). See [controller.cpp in monster_moto_shield branch](https://github.com/skohlbr/simple_2wd_robot/blob/monster_moto_shield/simple_2wd_control_arduino/firmware/controller.cpp)