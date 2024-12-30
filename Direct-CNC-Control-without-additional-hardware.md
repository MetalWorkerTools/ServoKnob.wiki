The position of the RC servo can be controlled by the CNC controller without additional hardware. The **180°** RC servo uses a **pulse width** signal to position the servo. To set the angle to -90°, it needs a 0.5 ms pulse. To position at +90°, it needs a 2 ms pulse.  

The optimal PWM frequency has a period time of 2 ms so a 500 Hz signal would be ideal. Because the RC servo will disable if no pulse signal is detected, the actual frequency should be a fraction small than 500 Hz so a 2 ms second **pulse** can be set.

The actual output frequency will depend on your CNC controller. FluidNC has a default frequency of 5000 HZ and this frequency can be set in the (xxx.yaml) configuration file. The Grbl UNO has a default frequency of 980 Hz and this frequency can be set to 490 Hz in the cpu_map.h file.

If the CNC controller uses a 490 Hz PWM signal to set the spindle speed, the period time of this signal is 2041 ms. If you set the controller spindle speed range from 0 to 2041 RPM, a setting of 1000 RPM will set the RC servo to the +90° (max) position. A setting of 250 RPM, will set the RC servo to the -90° (min) position. So the full range of the RC servo can be utilized.

