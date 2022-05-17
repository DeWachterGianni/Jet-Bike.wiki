# Disclaimer: Please don't recreate my project, since it is not safe!


***


# What did I make?
![](https://github.com/DeWachterGianni/Jet-Bike/blob/main/Github%20Data/Pictures/Bike.jpeg)

# Why?
Well I like jet engines... Wanted to test the power so I put it on my old bike.

# Did it work?
YES! I reached about **68km/h**, Almost **NICE!**

# What did I use?
* Teensy 4.0 with Arduino IDE
* 2.8" SPI screen ILI9341
* Thumb throttle from Aliexpress
* Self-made pcb's from JLCPCB
* Jet engine stuff from evoJet
* Old bike

# The code
I must warn you, I coded this a while ago. It is a complete mess, looks like I vomited code... but hey it works.
You can find my code [here](https://github.com/DeWachterGianni/Jet-Bike/blob/main/Teensy_RC_Sketch/Teensy_RC_Sketch.ino).

# How everything connects
![](https://github.com/DeWachterGianni/Jet-Bike/blob/main/Github%20Data/Connection%20diagram.png)
* Note: The red connection from the Controller to the External Hub is an ethernet cable. This is so that I don't have to connect 3 seperate cables from the ECU to the Controller.
* Note: The EDT-sio port on the ECU can also be used to connect the [EDT](https://github.com/DeWachterGianni/Jet-Bike/blob/main/Github%20Data/Pictures/EDT.jpg).

# How to start
1. Power every thing on and connect everything
2. Place rocker switch in full forward position ( Green on display, PWM range is set to 1250 - 2000 )
> TH : run-
3. Give 100% throttle for a brief moment to arm
4. Release throttle
> TH : rel-
5. Engine will start automatically

# Messages possible by the ECU
The ECU constantly sends out serial data with stats about the engine. This via the EDT-sio connector on the ECU. This data can change in each state the engine is in. ( Engine off, or running ... )
The data send by the ECU is always 16 bytes long. There are 2 lines on the EDT so I have to check which line is send to get the required data out of it.

![](https://github.com/DeWachterGianni/Jet-Bike/blob/main/Github%20Data/Info_edt_screen.png)

### Note
If the jet engine is NOT fully running ( eather off, in startup... ), than will the TH on the first line of the sceen be a code of information. This can be one of the following things.

* lock : The remote is locked, throttle and trim are off
* stop : Engine off
* run- : PWM is set to 1250 and the engine can be started, shown as 'Continue' in my code
* rel- : Release throttle to start engine ( more info in 'How to start')
* glow : Preheating the igniter
* spin : Spinning up the turbine
* heat : Heating up the engine
* acce : Accelerating the turbine
* cal. : Calibrating the fuel system ( the ECU does this by briefly going to full throttle )
* idle : Engine is idle and ready for use
* -off : Engine is turning off, triggered by the release of the throttle en turning off the trim ( Rocker switch to red aka PWM set to 1000)
* cool : Cooling down the engine after use

# PWM signal range that is used
The range sits between 1000 - 2000
* 1000 - 1250 : remote locked
* 1250 - 2000 : throttle 0 - 100%