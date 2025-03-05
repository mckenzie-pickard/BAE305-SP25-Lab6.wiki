Welcome to the BAE305-SP25-Lab6 wiki!

const int trigPin = 11;

const int echoPin = 12;

float duration, distance;

void setup() {

    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);
    Serial.begin(9600);
}

void loop() {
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

Question 4
a) What is the resolution? One hundreth of a centimeter (limited by ruler graduations)
b) Is it approximately plus or minus 0.2 cm of the actual measurement from the ruler.

Part 2- Move it
3. Question: What is the minimum speed number for the motors to move forward? 
* 75

