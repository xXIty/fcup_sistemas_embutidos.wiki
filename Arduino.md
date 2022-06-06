# Arduino 

This system is responsible for:
- Receiving the inputs from the physical interactive interface (buttons)
- Forward the input from the buttons to the [[Raspberry Pi| Raspberry Pi Insights]]
- Control the leds  

## Arduino + Physical interface assembly
<p align="center">
  <img src="https://user-images.githubusercontent.com/59899809/172219747-4f0f365a-73cf-404c-b21a-3bda640dd152.jpg" width=35% height=35% alt="Buttons photo"/>
</p> 

This is a picture of what we have built in terms of hardware.
As we can see we have:
- Two bread boards with the buttons displayed
- One bread board for the two leds 

The cables are divided by colors. The ones that are connected to the Arduino work as it follows: the yellow wires are related to the leds, white wires are relative to the columns and the two green wires are one for each row.
Right now we are working with two rows and eight columns but this interpretation is made by the Arduino. It is this flexibility on the interpretation that allows us to move the wires into any pin to get the desired configuration.     

### Matrix approach 

Since we intended to have 64 buttons and 64 leds connected to the Arduino we had to find a solution to not having to use 128 pins. The method we chose was building a matrix with the button display. The following image shows a representation of this.

<p align="center">
  <img src="https://user-images.githubusercontent.com/59899809/172216053-bb7fe3b4-f7e9-4c92-bf9f-7a134ec31b4a.jpg" width=35% height=35% alt="Button Matrix Diagram"/>
</p>

For this approach to work we had to make a function to see what button is being pressed. This function is 'get_button_pressed()', and it works by activating the current in each column at a time. After we have current in a column we run through the rows looking for a positive reading. If we get a positive reading we can get the position by crossing the column and row we are in.

### Button mapping

<p align="center">
  <img src="https://user-images.githubusercontent.com/59899809/172215852-f9256d49-72f8-44fd-8095-dfdf073a2c1f.jpg" alt="Button mapping"/>
</p>

This image represents how the Arduino understands the playing board. The output the Arduino is going to send to the Raspberry Pi is basically the integer connected to the square that just got pressed. The translation of this number into a chess board square (for example 'a2') is done by the Raspberry Pi.

## Led Control 

We are using a system of ACKs (acknowledgment) for the input we receive from Raspberry Pi. After successfully sending a move to the engine we always wait for an ACK. This ACKs can arrive to us in the form of a 0, 1 or 2. 
If we get a 0 it means that the move was successful and we should light up the green led to represent it; if we get a 1 it means that the move we tried to do was illegal and therefore we should light up the red led; and finally 2 is used to keep both leds turned off, this is used when we have only pressed the first button and we haven't made a full move yet so it wouldn't make sense to light any of the leds.

## Arduino State Machine

<p align="center">
  <img src="https://user-images.githubusercontent.com/59899809/172248878-11e6ee34-8a2d-4f50-863e-62414dbfbff0.PNG" width=55% height=55% alt="Arduino State Machine"/>
</p>

This is a representation of the state machine regarding the Arduino.   
