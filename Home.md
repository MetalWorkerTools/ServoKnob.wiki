A PWM controlled RC servo that rotates a potentiometer to set the motor speed by a CNC controller.  

A small micro controller (ESP32-C3) monitors the PWM signal from a CNC controller. The micro controller positions a RC servo depending on the PWM duty cycle. The RC servo turns the knob that controls the motor speed. Doing so, "any" motor witch speed is controlled by a knob can be controlled by a CNC controller.  
The micro controller uses an OLED display and a rotary knob to control the motor speed manually and configure settings. For easy connection, there is a PCB designed using Eagle. You can also wire wrap the whole system. A Visual Studio Code project contains the firmware that is written in C++.

Use the [Issues page](https://github.com/MetalWorkerTools/ServoKnob/issues) to report issues.

## this page is under construction

