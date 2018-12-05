## BILL OF MATERIALS
|SL.NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE|DESCRIPTION ABOUT PART|QUANTITY REQUIRED|
|-----|---------|------------------------------------|----------------------|-----------------|
|1.|gripper|acrylic sheet,3mm|which is used to pick the objects|2|
|2.|gripper holder|acrylic sheet,3mm|which is used to connect or hold the gripper|2|
|3.|base|acrylic sheet,3mm|which is used to hold the whole body of the robot|1|
|4.|arm|acrylic sheet,3mm|which is connected to gripper holder|2|
|5.|gears|acrylic sheet,3mm|which helps in movement of the gripper|2|
## CIRCUIT DIAGRAM
# ![screenshot 3](https://user-images.githubusercontent.com/42936287/49457240-54d66e80-f79f-11e8-9bdf-182c1eea0bed.png)
 ## FLOWCHART      
![screenshot 5](https://user-images.githubusercontent.com/42936287/49492533-81c16a80-f80d-11e8-8ead-02dec2f7dd40.png)
## TEST PLAN 
### At the end of the sprint 3,we had expected our integrated conveyor belt along with the ultrasonic sensors and sorting boxes powered by servo motors to perform the desired function of sorting three cubical boxes of different dimension and place at different angles as written in the arduino code.. 
## FABRICATED SYSTEM
![img_20181205_112529](https://user-images.githubusercontent.com/42936287/49493475-2002ff80-f811-11e8-9a3d-7170b386e666.jpg)
## TEST RESULTS
### Here in this phase we have to build the main body and base of the bot using acrylic sheet .And assemble them and insert electronic components wherever needed.
## STATEMENT OF EXPENDITURE
|SL NO.|Item with description|Quantity|Price in Rs.|
|------|---------------------|--------|------------|
|1.|Ultrasonic sensors|2|120*2=240|
|2.|Crepe bandage|1|180|
|3.|Adaptor 12v,5v|1|500|
|4.|Foam board,3mm|1|80|
|5.|Dc motor,10rpm|1|250|
|6.|Servo motors|3|1200|
|7.|Arduino mega|1|950|
|8.|Insulating tape|1|-|
|TOTAL--|--------------------|--------|3750|
## .LIMITATIONS OF PRESENT WORK AND FUTURE SCOPE
### 1.It can sort objects of only three different dimensions. To be more specific only a cubical box.
### 2.At a time only one box can be placed on conveyor belt.
### 3.The placing of the boxes on the conveyor belt is manual.
### 4.It only sorts the boxes and places at defined angles in arduino code. and designed for the same purpose. it does not indicate the task completion and the number of boxes of each category that has been sorted  
## ARDUINO CODEE
#include <Servo.h>
int trigPin1=2;//sensor output controlling dc motor 
int echoPin1=3;//sensor  input controlling dc motor

Servo myservo1;  //Right  side servo
Servo myservo2;  //Left side servo
Servo myservo3;  //Base servo
Servo myservo4;  //Gripper servo


int trigPin2 = 6;//Sensor output controlling servo motor
int echoPin2 = 7;//Sensor input  controlling servo motor
 long duration,duration_2;
 int distance,distance_2;
void setup() { 
  Serial.begin(9600);
pinMode(trigPin1,OUTPUT);
pinMode(echoPin1,INPUT);
pinMode(4,OUTPUT);//IN1
pinMode(5,OUTPUT);//IN2
pinMode(trigPin2,OUTPUT);
pinMode(echoPin2,INPUT);
 myservo1.attach(8);
 myservo2.attach(9);
 myservo3.attach(10);
 myservo4.attach(11);

}

void loop() {
digitalWrite(trigPin1,HIGH);// Side ultrasonic sensor works
 delayMicroseconds(1000);
digitalWrite(trigPin1,LOW);
duration=pulseIn(echoPin1,HIGH);
distance=(duration/2)/29.1;
Serial.print(distance);
//Serial.println(CM);
delay(10);
digitalWrite(trigPin2,HIGH);// Side ultrasonic sensor works
 delayMicroseconds(1000);
digitalWrite(trigPin2,LOW);
duration_2=pulseIn(echoPin2,HIGH);
distance_2=(duration_2/2)/29.1;
Serial.print(distance_2);
//Serial.println(CM);
delay(1000);


if(distance>10)
{
  digitalWrite(4,HIGH);
  digitalWrite(5,LOW);
  
}
else if(distance<9)
{
  digitalWrite(4,LOW);
  digitalWrite(5,LOW); 
delay (1000);


  if(distance_2==13||distance_2==12)
{
  myservo3.write(0);  
   myservo3.write(150);
 delay(3000);
 myservo1.write(0);
 myservo2.write(20);
  delay(2000);
 myservo4.write(120);
 myservo4.write(0);
 delay(2000);
  myservo1.write(25);
 myservo2.write(0);
  delay(2000);
 myservo3.write(160);
   myservo3.write(0);
 delay(3000);
 myservo1.write(0);
 myservo2.write(25);
  delay(2000);
 myservo4.write(0);
 myservo4.write(120);
 delay(2000);
 myservo1.write(20);
 myservo2.write(0);
  delay(2000);
}

  else if(distance_2==10||distance_2==11)
{
  myservo3.write(0);  
   myservo3.write(160);
 delay(3000);
 myservo1.write(0);
 myservo2.write(15);
  delay(2000);
 myservo4.write(120);
 myservo4.write(0);
 delay(2000);
  myservo1.write(30);
 myservo2.write(0);
  delay(2000);
 myservo3.write(160);
   myservo3.write(30);
 delay(3000);
 myservo1.write(0);
 myservo2.write(15);
  delay(2000);
 myservo4.write(0);
 myservo4.write(120);
 delay(2000);
 myservo1.write(20);
 myservo2.write(0);
  delay(2000);
}
   else if(distance_2==8||distance_2==9)
{
  myservo3.write(0);  
   myservo3.write(160);
 delay(3000);
 myservo1.write(0);
 myservo2.write(15);
  delay(2000);
 myservo4.write(100);
 myservo4.write(0);
 delay(2000);
  myservo1.write(30);
 myservo2.write(0);
  delay(2000);
 myservo3.write(160);
   myservo3.write(90);
 delay(3000);
 myservo1.write(0);
 myservo2.write(15);
  delay(2000);
 myservo4.write(0);
 myservo4.write(150);
 delay(2000);
 myservo1.write(20);
 myservo2.write(0);
  delay(2000);
}
}
}