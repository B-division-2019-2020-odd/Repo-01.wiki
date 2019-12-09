# Sprint 1:

##  Building  phase


## Sub system name:
 Cleaning mechanism

## Fabrication plan:  

Foam sheet as support for duster

 Aluminium c channel as base for rack and pinion

 Rack and pinion

                      
## Interaction aspect details: 
 If dc motor gets on then pinion starts to move on rack along with duster that cleans the 
  board appropriately .

## Program :

   void setup()

                        {

                           Pinmode(1,OUTPUT);//motor

                           Pinmode(2,OUTPUT);//motor

                           Pinmode(3,OUTPUT);//led

                           Pinmode(4,OUTPUT);//led

                     }

                   Void loop()

           {

                 Char data;

                 Data= serial.read();

                 If(data==’1’)

            {

               digitalWrite(1,HIGH);

               digitalWrite(2,HIGH);

           }

               If(data==’2’)

            {

               digitalWrite(1,LOW);

               digitalWrite(2,HIGH);

          }

             If(data==’3’)

           {

               digitalWrite(1,HIGH);

              digitalWrite(2,HIGH);

         }

        }



        
        
                         

## Built sub system image : 
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/sub%20sys%201.jpeg?raw=true)



## Sprint 1 : Testing phase


## Functionality test report :  
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/Screenshot%20(47).png?raw=true)



## Integration test results : 
To build this sub system , firstly we have attached pinion to dc motor shaft that pinion moves on rack . we also attached supporting frame to dc motor which holds sponge to erase board. At the bottom of duster we have attached wheels and we have made track to move those wheels on it . 


## Performance test result : 
We have built an app to control the movement of the duster by pressing RIGHT,LEFT and STOP button. 
