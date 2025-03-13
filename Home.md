Welcome to the BAE305-SP25-Lab6 wiki!
# Lab Report for Lab 6 of BAE305 Spring 2025
# Lab 6: Moving with Purpose - Sensing and Mobility for Basic Robot Applications
* By: Philip Caldbeck and McKenzie Pickard
* 12 March 2025

# Summary
The goal of this lab was to develop a basic collision-avoidance system for a robot by integrating an ultrasonic sensor with motor control. The ultrasonic sensor was used to measure distances to nearby objects, and an H-Bridge motor driver controlled the robot's movement based on the sensor readings. 

During the lab, the ultrasonic sensor was connected to an Arduino-based system to detect obstacles, and a motor control algorithm was implemented to adjust the robot's movement. The program enabled the robot to move at different speeds and stop when an object was detected within a set range. The experiment successfully demonstrated the robot's ability to sense and react to obstacles, enhancing understanding of sensor integration, motor actuation, and autonomous navigation principles. 

## Materials
* SparkFun Inventor's Kit:
   * RedBoard
   * Ultrasonic Sensor
   * Two Motors
   * Motor Driver

# Assembly Procedure

### Part 1 - Learn to Listen

* Build the circuit as shown in figure 1. After you connect the ultrasonic sensor, connect the VCC pin to the + voltage on the board, the Trig pin to pin ~11 on the RedBoard, the Echo pin to the 12 pin on the RedBoard, and the GND to the ground on the circuit board. 
* Connect the RedBoard to the computer and start up the Arduino IDE. Make sure to set the code to the correct arduino board.
* On the Arduino IDE, program an algorithm that reads the distance from the sensor and send the value over serial communications. 
* Use this as reference when creating the code. You will need to change the PIN numbers in the code for ECHO and TRIG. [Distance From Sensor-Arduino IDE](https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1)
* Save the code.
* Answer the given questions before moving onto the next part. 

### Part 2 - Move It

**Figure 4:**

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab6/blob/main/Image%20(1).jpeg?raw=true" width="700" height="500">

* Build Figure 4. Move the ultrasonic sensor towards the bottom of the circuit board to make room for the Motor Driver. Change the pins from ~11 and 12 to 7 and ~6 respectively. 
* Set up the right side of the Motor Driver: connect the PWMA to pin ~11 on the Red Board, AI1 to 12, AI2 to 13, STBY to + voltage, BI1 to 8, BI2 to ~9, and PWMB to ~10. GND is left alone with no wired connection.  
* Set up the left side of the Motor Driver: Connect VM to pin VIN on the RedBoard, VCC to + voltage, GND to GND, A01 to one of the red wires on the motor, A02 to the black wire on the motor, B02 to the black wire on the other motor, and B01 to the red wire on the other motor. The bottom GND pin is left empty. 
* Triple check your wiring to make sure it is connected properly. It helps to have a fresh pair of eyes to check it.
* If you need to reset up the arduino on the Arduino IDE program, do so.
* Write a code to control the movement of both motors using the link as guidance.[Controlling Motor Movement - Arduino IDE](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot) 
* Insert commands via serial port to move both motors at 3 different speeds: slow, medium, fast. Save the code in a separate file.
* In the code you just created, make it to where the code makes the motors move as if the robot were turning right, left, and going backwards at any speed. Save it as a separate code.
* Put together the code from Part 1 and the one just created.  These codes together should make the motors stop when the distance measured is less than 10cm. Save the code. 

## Test Equipment
* Computer Running Arduino IDE

## Test Procedures
**1. Ultrasonic Sensor Test (Distance Measurement)**
Objective: Verify accurate distance readings from the sensor.

Steps:

Upload the sensor code to the Arduino.

Open the Serial Monitor in the Arduino IDE.

Place an object at varying distances.

Compare the sensor readings with a ruler.

**2. Motor Control Test (Basic Movement & Speed Control)**
Objective: Ensure motors respond correctly to serial commands.

Steps:

Upload the motor control code to the Arduino.

Open the Serial Monitor and enter movement commands:

"f slow" → Forward at slow speed

"b medium" → Backward at medium speed

"l fast" → Left turn at fast speed

"r slow" → Right turn at slow speed

"stop" → Stop movement

Observe motor responses and ensure correct behavior.

Adjust speed values in code if needed for smooth movement.

*Note: For some reason a single space following the word "stop" was required when entering the stop command to actually stop the motor. We were unable to fix this issue but understand that the "if statement" portion of the code associated with the stopping function is to blame.

**3. Collision Avoidance Test**
Objective: Verify the robot stops when an obstacle is detected.

Steps:

Upload the final integrated code (sensor + motor control).

Command the robot to move forward ("f fast").

Gradually move an object into its path.

Confirm the robot stops when the object is within 10 cm.

Remove the obstacle and confirm the robot resumes movement when commanded.

Repeat with different speeds and directions.

**4. Full System Test**
Objective: Ensure all components work together reliably.

Steps:

Reset the Arduino and power on the system.

Issue movement commands and introduce obstacles at random distances.

Monitor responsiveness and stopping accuracy.

# Results

**Figure 1:** Wiring for ultrasonic distance sensor.

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab6/blob/main/IMG_2831.jpg" width="350" height="500">

**Figure 2:** Proof of measurement accuracy to compare with "sensed" value shown in Figure 3. Note that the curved edge of the textbook increased the difficulty of measurement, as discussed in the **Discussion** section.

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab6/blob/main/IMG_2832.jpg" width="350" height="500">

**Figure 3:** Distance output printed into the serial readout within the Arduino IDE.

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab6/blob/main/IMG_2835.jpg" width="350" height="500">

Code 1
~~~~
const int trigPin = 11;

const int echoPin = 12;

float duration, distance;

void setup() 
{
    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);
    Serial.begin(9600);
}

void loop() 
{
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);


duration = pulseIn(echoPin, HIGH);

distance = (duration*0.0343)/2;

Serial.print("Distance:  ");
Serial.println(distance);
delay(100);
}
~~~~

Code 2: Code with Sensor
~~~~
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/
const int trigPin = 6;

const int echoPin = 7;

float duration, distance;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speed;               //the distance to travel in each direction
int angularVelocity;

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed");
  Serial.println("slow, or medium, or fast");
  Serial.println("Example command: f slow");


 
}

/********************************************************************************/
void loop()
{
  {
    duration = pulseIn(echoPin, HIGH);

   distance = (duration*0.0343)/2;
   if (distance < 10)
    {
      {
        rightMotor(0);
        leftMotor(0);
      }
    }

   Serial.print("Distance:  ");
   Serial.println(distance);
   delay(100);
  }
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil('\n');           //read the characters in the command until you reach the second space
      
      if(speed == "slow")
        {
          angularVelocity = 75;
        }
     else if(speed == "medium")
     {
        angularVelocity = 130;
      }
      else if (speed == "fast")
      {
        angularVelocity = 250;
      }
      else if (speed == "")
        {
          angularVelocity = 0;
        }
      
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(angularVelocity);

      if (botDirection == "f")                         //if the entered direction is forward
      {
         rightMotor(angularVelocity);                                //drive the right wheel forward
          leftMotor(angularVelocity);                                 //drive the left wheel forward
      }
      else if (botDirection == "b")                         //if the entered direction is forward
      {
         rightMotor(-angularVelocity);                                //drive the right wheel forward
          leftMotor(-angularVelocity);                                 //drive the left wheel forward
      }
      else if (botDirection == "l")                         //if the entered direction is forward
      {
          rightMotor(angularVelocity);                                //drive the right wheel forward
          leftMotor(-angularVelocity);                                 //drive the left wheel forward
      }
      else if (botDirection == "r")                         //if the entered direction is forward
      {
          rightMotor(-angularVelocity);                                //drive the right wheel forward
          leftMotor(angularVelocity);                                 //drive the left wheel forward
      }
      else if (botDirection == "stop") 
      {
        rightMotor(0);
        leftMotor(0);
      }
      
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

}

/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
~~~~

# Discussion

### Part 1-Learn to listen

4. What is the resolution of this sensing system? Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

(a) Our system's resolution is approximately one-hundredth of a centimeter. Our resolution is limited by the ruler graduations, which are in millimeters. The human eye has a resolving power that can only effectively gauge distance to about one-tenth of a millimeter.

(b) It is approximately plus or minus 2 millimeters of the actual measurement from the ruler. The inaccuracy of our measurement could partially be attributed to the difficulty of measuring the distance with the ruler since the sensor surface and our object are not completely parallel. Furthermore, calibration of the sensor was not performed. Had we performed multiple tests, we could have included an adjustment factor into the distance calculation portion of the code. This would greatly reduce the discrepancy in our "measured" vs. "sensed" distance.

### Part 2-Move It

3. What is the minimum speed number for the motors to move forward?

We found the minimum speed number for the motors to move to be 75.

# Conclusion

In this lab, one of the major deliverables was to successfully integrate an ultrasonic sensor with motor control to build a reliable and simple collision-avoidance system. The program we wrote allowed the sensor to control the motors given a clearance distance of 10cm. During the lab, we demonstrated the robot's ability to navigate autonomously and respond to changing conditions in the environment. The resolution of our system was approximately ±2 mm. However, our system needs further development as both very large and very small distances led to highly inaccurate results. This experiment enhanced our understanding of sensors and how to use them in controlling auxillary components. A key takeaway of this lab is that effective obstancle avoidance requires precision in the sensor calibration, which in many cases, requires large amounts of test data and repeated trials.