### Date Launched: May 4, 2020
### Date Delivered: June 2, 2020
# Hardware
## Circuit Schematic
![image](https://user-images.githubusercontent.com/46327849/82850963-47013580-9ecc-11ea-8b64-bf44e1a7fecc.png)
### Parts Used:
* Arduino UNO: Used to control all other electronics in the device. Receives analog input from the emg sensor and outputs commands to the servo shield and lcd screen via i2c communication.
* Myoware Muscle Sensor: Measures the EMG signal at the patient's muscle via 3 gel electrodes. Outputs a 10 bit ADC signal (range of 0-1023) to the analog pin A0 of the Arduino UNO. Datasheet: https://cdn.sparkfun.com/datasheets/Sensors/Biometric/MyowareUserManualAT-04-001.pdf
* Servo Controller (PCA 9685): 16-channel servo controller. Receives 5V power input from the external power supply and control input from the Arduino via I2C interface. Can control up to 16 servos using PWM signals (pulse with modulation). 
Datasheet: https://cdn-learn.adafruit.com/downloads/pdf/16-channel-pwm-servo-driver.pdf
* LCD Screen (SSD 1306): 0.96" 126x64 OLED screen. Displays to the patient calibration instructions. Communicates with the Arduino via I2C interface. Datasheet: https://components101.com/oled-display-ssd1306
* Linear Actuator (PQ-12-63-6-R): 6V servo motor with 3 input pins (VCC, GND, PWM). Controlled by the servo controller. Datasheet: https://www.actuonix.com/Actuonix-PQ12-R-micro-linear-servos-for-RC-p/pq12-r.htm
* Power Supply: 4x1.5V AAA batteries connected in series to yield a 6V power source
# Software
## Dependency Graph (Internal Modules)
![image](https://user-images.githubusercontent.com/46327849/82850331-f983c900-9ec9-11ea-95f6-486c8e03b197.png)
### Modules involved:
* Bionic_Arm_Controller (main file): Controls the arm (receives EMG input and outputs signals to servo motors) by calling functions from other modules.
* Arm_Settings: Contains all dynamic parameters that the user can change in the code.
* Arm_Calibration: Runs the calibration for the arm. Collects samples from both resting and active states of the muscle and determines the signal threshold needed to separate between open and closed hand states. 
* Arm_Servo: Handles the direct control of the servos and allows other modules depending on it to call simple methods such as 'open finger' and 'close finger'
* Arm_Demo: Uses functions from the Arm_Servo library to execute a pre-determined set of maneuvers with the arm.
* Arm_Screen: Handles display commands to the OLED screen.
* Arm_Sampler: Collects an EMG sample from the analog pin and outputs a close or open command. 
## Calibration Algorithms
### Basic Calibration
1. A certain number of samples is taken for each resting and contracted states. 
2. All sampled values for each state are averaged 
3. A threshold level is chosen in within the range between the 2 averages. This threshold level is arbitrarily located in the 20 percentile of this range.  
### Advanced Calibration
1. Steps 1 and 2 from the previous 'simple calibration' algorithms are followed.
2. 10 Different candidate values lying within the range of 2 averages are chosen for the threshold. 
3. Information for each candidate is stored in a struct that contains: a) The threshold value of the candidate b) The number of true positives it achieves (initialized to zero) and c) the number of false positives it achieves (also initialized at zero). An array of 10 structs is constructed to store all the information regarding the 10 candidates. 
4. The user is asked to perform 10 repetitive intervals of single contraction followed by a short relaxation time. 
5. During each of the single contraction phases, the user must perform atleast one contraction and all the data sampled during that interval are stored in the 'trainingData' array.  
6. For each sample in the training data array trainingData, i, and for each candidate's threshold value, j, whenever the sample is above a certain candidate threshold, the true positive score for this threshold is incremented. The score can only be incremented once for each contraction phase. 
7. A similar approach is used to determine the false negative score for each candidate from the relaxation phase of each cycle. The data for this phase is also stored in the trainingData array, overriding the previous dataset completely. Whenever one of the values in the resting dataset exceeds the threshold value of a certain candidate, the corresponding false positive score is incremented by 1. Again, this score can be only incremented once per cycle. 
8. Starting from the highest candidate threshold, we check each candidate until we satisfy 2 conditions: a) A true positive score of atleast 8/10. b) A false positive score equal to or less than 3/10. 
9. This candidate becomes the actual threshold that the function returns. This threshold is used to close the arm when it's in opening state. 
10. Another threshold level is chosen to be slightly above the average minimum baseline. This level is used when opening the arm from a closed state. 

Note: It might be possible to use some binary search algorithm to obtain more accurate results for the threshold level. We could have 3 candidate levels (low high middle) and then determine if the candidate lies in low-middle or middle-high range, The function would then be called on that range and the number of calls would repeat until a certain level of precision is achieved.  

# Testing
## List of Tests Conducted
1. Resting Hand False Positives: The arm is placed in a resting position for 1 minute and the number of times the hand contracts is counted as false positives. 
2. Moving Elbow False Positives: The arm is still in resting state but the elbow is gently moving for 1 minute. The number of false contractions is also counted.
3. Hand Tapping False Positives: The arm is in resting state for 1 minute and is tapped by the other arm. False positives are counted.
4. 10 Contractions: 10 successive contractions are made. The number of successful contractions is counted (correct open response and close response)
5. 10 Contractions with 10 Second Hold: 10 contractions are made with a 10 second hold during the closed hand position. The number of trials where the hand stays closed is counted. 
6. Glass Cup Test: A glass cup is moved from 2 points 30 cm apart. Out of 10 trials, the number of successful trials is counted.
7. Apple Test: An apple is moved between 2 points that are 30 cm apart. Out of 10 trials, the number of successful moves is counted. 
8. Dexterity test: 
## Test outcomes
Testing was done on 3 usage cycles (calibrate-operate-reset). The electrode was placed on the Flexor Carpi Ulnaris muscle.
| Test | Round 1 | Round 2| Round 3 |
| ------------- | ------------- | ------------- | ------------- | 
| Resting Hand False Positives |    0  | 0  | 0 |
| Moving Elbow False Positives |    1  |  1 | 0 |
| Tapping Hand False Positives |    0  |  1 | 0 |
| 10 Contractions | 10/10 |  10/10 | 10/10 |
| 10 Contractions with hold | 10/10 | 8/10  | 10/10 |
| Glass Cup Test | 3/10 |  2/10 | 2/10 |
| Apple Test | 5/10 | 7/10 | 9/10 |

# Final Evaluation and Design Limitations
### Mechanical System
* The Fingers are able to successfully contract when provided the appropriate actuation 
* The arm provided the sufficient grip force needed to hold the apple and the glass cup, even though the cup was not successfully lifted at most instances due to the lack of friction. 
* The surface lacks the friction needed to provide a reliable grip. This is manifested in the results obtained for the glass cup test, where enough friction is a critical factor in order to pass the test successfully. 
* The index finger was not moving according to its potential range of motion. This range of motion could be extended through modifying the chord and springs of the mechanical system.
* Internal friction between the chords is a possible source of inefficiency and must thus be mitigated in future iterations. 
* The arm is incapable of performing fine motor tasks due to the a) The lack of a firm grip b) Low degrees of freedom (only 4) c) Simple control control due to low quality input (only 1 channel), which further reduces variability of motion among those degrees of freedom. 
### Electronics and Control System
* An acceptable rate of false movements was observed, which means that the calibration algorithm is successful in determining the threshold values for the incoming EMG signal. 
* The input information obtained from the a single EMG signal was well exploited. In other words, the signal is used to a high degree of its potential to yield reliable information used to regulate the output.  
* The servo motors experienced occasional jamming, which is when lower voltages are supplied (at around 5.5V). For further iterations, it will be best to consider other options for servo motors as well as a steady voltage power supply (could involve step down regulation). 
* Electronic Hardware took up a considerable amount of space, more compact layouts must be designed for future iterations, which includes soldering. 
* Limited function (only open-close) arises from the fact that input information comes only from 1 emg channel. Future iterations must rely on multiple channels to get a more fine input, which can map into a wider spectrum of outputs. 
