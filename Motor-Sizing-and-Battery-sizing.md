# MOTOR SIZING
### Density of acrylic: 
 1.185g/cm(cubic)
### Volume:
 **L*B*H**=12cm * 5cm * 1.5cm=90cm(cubic)
### Mass:
**Density*Volume**= 106.6g = 0.1066kg
## Force required for up and down movement of stick is:
**F=w*g**

 F=0.1066*9.8

 F=1.04468kg-ms^-2

## Radius is r=6cm
  Torque for motor required is:
  **T=F*r/9.8**

  T=(1.04468*6)/9.8

  T=0.6396kg-cm
  ## FOS: 1.2
  Total torque = FOS*T
               = 1.2 * 0.6396 
               = 0.76752kg-cm

## Our bot requires 0.76752kg-cm of torque for movement of sticks, so we can go for **Tower Pro SG – 90** with 1.8Kg-cm.
 
 # BATTERY SIZING

|Srno.|Components|Capacity|Quantity|Total capacity|
|-----|----------|--------|--------|--------------|
|1.|Servo motor|5V,650mA|7|4550mA|
|2.|Arduino UNO|5V,100mA|1|100mA|
|3.|LCD|5V,1mA|1|1mA|
|4.|LED|2V,18mA|1|18mA|
|5.|keypad|12V,30mA|1|30mA|
|6.|Switch|240V,3A|1|3A|


### Total Rating :
|Voltage rating|Current rating|
|--------------|--------------|
|5V|4651mA|
|12V|30mA|
|2V|18mA|

## Including Factor of safety
|Voltage rating|Current rating|
|--------------|--------------|
|5V|5581.2mA|
|12V|36mA|
|2V|21.6mA|

## FOS: 1.2
(Including FOS)
Required Adapters for our course project are: 

•5V,6A

•12V,1A

•2V,2A
