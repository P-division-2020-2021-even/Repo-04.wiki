# Motor Sizing

## DC Motor
* Mass of the body to hold(m)=0.5kg
* Diameter(D)=0.031m
* Acceleration due to gravity(g)=9.8m/s^2
* Coefficient of friction=0.45

## Force(F)

F=m*g
F=0.5*9.8=4.9N
Now considering friction
F=mg*coefficient of friction F=4.9*0.45 F=2.205N

## Torque
Torque=F*(D/2) T=2.205*(0.031/2) T=0.0341Nm

* Considering factor of safety(FOS)=1.5
* Final torque=TFOS=0.03411.5=0.0511Nm @12V
* By comparing with the table of specification 0.511kg/cm rated torque
* We need DC motor of 200rpm @ 12V

## Servo motor
* Mass of the body to hold(m)=0.05kg
* Diameter(D)=0.02m
* Acceleration due to gravity(g)=9.8m/s^2
* Coefficient of friction=0.45

## Force(F)
F=mg F=0.059.8 F=0.49N

Now considering friction

F=mgcoefficient of friction F=0.059.80.45 F=0.2205N

## Torque

torque T=F*(D/2) T=0.2205*(0.02/2) T=0.002205kg/cm

Considering factor of safety(FOS)=1.3 Find torque =TFOS =0.0022051.3 =0.002866

We need servo motor of specification Tower Pro SG-90 voltage 5V

# Battery Sizing

<img width="640" alt="battery sizing" src="https://user-images.githubusercontent.com/83950474/125206328-53994680-e2a4-11eb-8b81-f01772fc6a30.png">

## For 12V
Current drawn(C1)=900mA

## For 5V
Current drwan(C2)=700+100=800mA

## Now considering factor of safety FOS=1.3
C1=900*1.3=1170mA=1.17A
C2=800*1.3=1040mA=1.04A

## For time(t)=5hrs

 12V Battery required=1.17*5 =5.85Ah

 5V battery required=1.04*5 =5.2Ah








