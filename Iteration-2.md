### Date Launched: June 3, 2020
### Date Delivered: 
# Hardware
## Circuit Schematic
![image](https://user-images.githubusercontent.com/46327849/87334246-584de200-c50c-11ea-9b03-51ae92cff4e3.png)
### Soldered Circuit Board:

### Parts Used:
* Arduino Pro Mini: Used to control all other electronics in the device. Receives analog input from the emg sensor and outputs commands to the servo shield and lcd screen via i2c communication.
* Myoware Muscle Sensor: Measures the EMG signal at the patient's muscle via 3 gel electrodes. Outputs a 10 bit ADC signal (range of 0-1023) to the analog pin A0 of the Arduino UNO. Datasheet: https://cdn.sparkfun.com/datasheets/Sensors/Biometric/MyowareUserManualAT-04-001.pdf
* Servo Controller (PCA 9685): 16-channel servo controller. Receives 5V power input from the external power supply and control input from the Arduino via I2C interface. Can control up to 16 servos using PWM signals (pulse with modulation). 
Datasheet: https://cdn-learn.adafruit.com/downloads/pdf/16-channel-pwm-servo-driver.pdf
* LCD Screen (SSD 1306): 0.96" 126x64 OLED screen. Displays to the patient calibration instructions. Communicates with the Arduino via I2C interface. Datasheet: https://components101.com/oled-display-ssd1306
* Linear Actuator (PQ-12-63-6-R): 6V servo motor with 3 input pins (VCC, GND, PWM). Controlled by the servo controller. Datasheet: https://www.actuonix.com/Actuonix-PQ12-R-micro-linear-servos-for-RC-p/pq12-r.htm
* Power Supply: 7.4V Rechargable LiPo Battery. 
# Software
## Dependency Graph (Internal Modules)

### Modules involved:

## Calibration Algorithms

# Testing
## List of Tests Conducted


# Final Evaluation and Design Limitations
