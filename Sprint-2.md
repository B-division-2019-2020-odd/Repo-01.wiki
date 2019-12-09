# Sprint 2: 
## Building  phase

## Sub system name:
 Indication 

## Fabrication plan :
  Green LED
  Red LED 
  IR sensor

                                                                 
                                
## Interaction aspect details: 
 If start button is pressed then greed LED glows and if stop button is pressed then red LED glows and for left ang right movement of duster green LED glows.This is controlled by App.


## Program : 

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
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/WhatsApp%20Image%202019-11-26%20at%2010.32.04%20PM.jpeg?raw=true)



## Sprint 2 : Testing phase

## Functionality test report : 
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/Screenshot%20(74).png?raw=true)

## Integration test results :
we have connected 4 LED's  directly to arduino. these are attached to edge of the board .



## Performance test result :
2 red led and 2 green led .green indicates movement of duster and red indicates duster is in steady position .
