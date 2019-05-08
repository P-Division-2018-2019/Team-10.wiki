# 3D Model
![](https://user-images.githubusercontent.com/46952254/57305302-7052f600-70fe-11e9-97c6-891ac4ac78ec.PNG)
![](https://user-images.githubusercontent.com/46952254/57305299-7052f600-70fe-11e9-84ce-c5849e15e234.PNG)
![](https://user-images.githubusercontent.com/46952254/57305296-6fba5f80-70fe-11e9-8c6e-5ee5f2d6c954.PNG)
![](https://user-images.githubusercontent.com/46952254/57305300-7052f600-70fe-11e9-8732-ea27a96654e3.PNG)
![](https://user-images.githubusercontent.com/46952254/57305304-70eb8c80-70fe-11e9-9e00-d08f6d9fea10.PNG)

# Flow Chart 

![](https://user-images.githubusercontent.com/46952254/57275965-b6d43080-70bd-11e9-83f6-427998d976cb.PNG)

![](https://user-images.githubusercontent.com/46952254/57275977-bb004e00-70bd-11e9-9e2b-523fa6a7dfd5.PNG)

# Circuit Diagram
![](https://user-images.githubusercontent.com/46952254/57276441-462e1380-70bf-11e9-9aa4-d46ad78ab888.PNG)
# Bill of materials
|Sl.No|Part Name|Material with which the part is made up of|Description about Part|Quantity Required|Fabrication Process | 
|-----|---------|------------------------------------------|----------------------|-----------------|--------------------|
|1 |M6 Bolt  |Metal  | 35mm | 2 |  |
|2|12'' hook  |metal  |  |4  |  |
|3|single stand wire  |  |  |5  |  |
|4| cable tie |  |  |10  |  |
|5 | nylon rod | metal |16mm  |1  |  |
|6 |  nails|  |  |8  |  |
|7 |M5 blot  |metal   |35mm  |1  |  |
|8 |DC geared motor | - |9V  | 2 |-  |
|9 |nylon pipe  |  |8mm  |2  |  |
|10 | Micro Controller |Arduino mega  |  AT2560| 1 |-  |
|11 |U clamp   |metal  |2inch  |2  |  |
|12 |M6 Bolt  |Metal  | 50mm | 2 |  |
|13 |M3 Bolt  |Metal  | 10mm | 2 |  |
|14 |M2 Bolt  |Metal  | 20mm | 2 |  |



# sprint 1
# SUBSYSTEM 1:FRAME
![](https://user-images.githubusercontent.com/46929830/57300675-f2d6b800-70f4-11e9-8903-99dc229a8840.jpg)
Fabrication plan:
# sprint 2
# SUBSYSTEM 2:MOVEMENT OF MALLETS
![](https://user-images.githubusercontent.com/46929830/57300674-f23e2180-70f4-11e9-918b-2dbdc172e68e.jpg)
## Fabrication plan :
### Electronics components used:
1.aurdino mega
2.Relay
3.DC motors
4.Bread board
## Interaction details
|           |Sub System 1|Sub System 2|
|-----------|------------|------------|
| Energy Interaction| | |
|Data Interaction||*|
|Meterial Interaction|||
|Spatial Interaction|*|*|

## code

void setup() 
{
  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  Serial.begin(9600);
 

}

void loop() {
  int data,i;
  data=Serial.read();
  Serial.println(data);
  if(data=='2')
  {
    for(i=0;i<3;i++){
  digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(200);
  digitalWrite(7,LOW);  
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(100);
  digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(250);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(150);
  digitalWrite(7,HIGH);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(200);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(100);
   digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(250);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(150);
   digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(200);
    }
  // put your main code here, to run repeatedly:
  }
  else if(data=='1')
  {
    for(i=0;i<3;i++){
     digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(300);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(300);
  digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(300);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(300);
  digitalWrite(7,HIGH);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(600);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(600);
   digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(600);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(600);
  }
  }
  else if(data=='3')
  {
    for(i=0;i<3;i++)
    {
    digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(500);
 digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(600);
  digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(600);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(300);
   digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,LOW);
  delay(300);  
    }
  }
  else if(data=='4')
  {for(i=0;i<3;i++)
    {
     digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(300);

  digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(300);
   digitalWrite(7,HIGH);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(300);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(400);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(400);
     digitalWrite(7,HIGH);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  delay(400);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(400);

  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  delay(400);
  }
  }
  else if(data=='5')
  {
    digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,LOW);
  }
  
}

# Abstract

According to the need statement given we were asked to build a musical bot. we chose timpani as musical instrument and prepared timpani musical bot and named it as " Saul’s musical bot".Our team had designed four models for the given need statement and choose the best one for implementation based on pugh chart.
Our bot consisted of two dc motors,a bluetooth for user entering choice,Aurdino,breadboard,male to male jumper wires,male to female jumper wires,the timpani and its mallets.Our bot can play 4 tunes via bluetooth.I.our bot can play the tunes whenever the user enters it.
From this course and our project we learnt team work,communication skills ,management,programming skills,basic operations of aurdino,interfacing of aurdino MEGA 2560 with different kinds of actuators,sensors,building of an MIT app for user entry choice.Lastly we learnt the most important thing is the ethics which every engineer needs to follow when they are preparing a project. Future scope of this bot would be by playing whichever song the user wishes he/she can enter the tune via bluetooth and there is no human interference as the bot can play by itself the tunes from the written programs. we would like to thank the the faculty of engineering exploration course for giving us this kind of experience and knowledge which is essential for every engineer.




