# Sprint 3: Building  phase

## Sub system name:
 App controller

## Fabrication plan:
  Bluetooth
  App
                  

## Interaction aspect details: 
 App consists 3 buttons- LEFT,RIGHT, STOP
With the help of this app, we control the movement of the duster.

## Program
 void setup()
 {

        pinMode(4,OUTPUT);//green led
        pinMode(5,OUTPUT);//green led
        pinMode(6,OUTPUT);//red led
        pinMode(7,OUTPUT);//red led

 }

 void loop()
  {

   char data;
   data=Serial.read();
if(data=='1')//LEFT
   {
    
      digitalWrite(4,HIGH);//green led on
      digitalWrite(5,LOW);//green led on
      digitalWrite(6,HIGH);//red led off
      digitalWrite(7,HIGH);//red led off
   }

if(data=='2')//RIGHT
   {
    
      digitalWrite(4,HIGH);//green led on
      digitalWrite(5,LOW);//green led on
      digitalWrite(6,HIGH);//red led off
      digitalWrite(7,HIGH);//red led off
   }

if(data=='3')//STOP
   {
    
      digitalWrite(4,HIGH);//green led off
      digitalWrite(5,HIGH);//green led off
      digitalWrite(6,HIGH);//red led on
      digitalWrite(7,LOW);//red led on
   }











## Built sub system image : 
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/bluettt.jpeg?raw=true)



## Sprint 3 :
 Testing phase

## Functionality test report : 
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/Screenshot%20(77).png?raw=true)


## Integration test results :
 We have connected bluetooth module to arduino which works  with the help of appbuilt by us.

##  Performance test result : 
As we press left right or stop in white board cleaner app, duster moves according to it.

