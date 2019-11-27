# Sprint 1:

##  Building  phase


## Sub system name: Cleaning mechanism

## Fabrication plan:  

### Foam sheet as support for duster

### Aluminium c channel as base for rack and pinion

### Rack and pinion

                      
## Interaction aspect details: 
### If dc motor gets on then pinion starts to move on rack along with duster . that cleans the 
###   board appropriately .

## Program :

  ### void setup()

###                        {

###                           Pinmode(1,OUTPUT);//motor

###                           Pinmode(2,OUTPUT);//motor

###                           Pinmode(3,OUTPUT);//led

###                           Pinmode(4,OUTPUT);//led

###                     }

###                     Void loop()

###            {

###                      Char data;

###                 Data= serial.read();

###                 If(data==’1’)

###            {

###                digitalWrite(1,HIGH);

###                digitalWrite(2,HIGH);

###            }

###               If(data==’2’)

###            {

###                digitalWrite(1,LOW);

###                digitalWrite(2,HIGH);

###           }

###              If(data==’3’)

###           {

###                digitalWrite(1,HIGH);

###                digitalWrite(2,HIGH);

###          }

###         }
### ### 


        
        
                         

### Built sub system image : 
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/WhatsApp%20Image%202019-11-26%20at%206.53.47%20PM.jpeg?raw=true)




# Sprint 1 : testing phase


# Functionality test report :  
![](https://github.com/B-division-2019-2020-odd/Repo-01/blob/master/Screenshot%20(47).png?raw=true)



### Integration test results :


###  Performance test result : 
