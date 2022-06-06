# Embedded systems project - Intelligent Chessboard

## Description of the project 

This was a project done for the curricular unit of Embedded systems in Faculdade de Ciências da Universidade do Porto. In this project our objective is to create a whole around working smart chess board. For this we combined three different systems, them being: 
- [[Arduino]] 
- [[Raspberry Pi|Raspberry Pi Insights]]
    - [[Android (Web App) |Web App]]
    - [[Chess game management]]
    
Our idea was to implement a combination of buttons and leds into a normal chess board. For each square of the board we would have a button and a led, and the game would be played by inputing moves using the buttons. 

This works by every move being composed of two button pushes, where the first button pressed relates to the piece we want to move and the second press should be of the button related to the square where we want to move our piece.   
After stating the move we are trying to do, the leds on those squares will light green if the move is considered valid and red if the opposite. It is to note that this project doesn't relate to a chess board that moves the pieces for itself, so after confirmation of validity the user must do the move manually. Another feature about the leds would be that when the piece to be moved is chosen (first press of the button) the leds would light up on the squares of all possible moves that piece has or even the best move possible (according to the chess engine).

All the management of the buttons and leds is related to [[Arduino]]. We used bread boards to do the connections of all the buttons and leds. So that we wouldn't have to use 64 pins of the Arduino just for the buttons we went with a matrix approach. Instead of every button having a individual connection to the Arduino we made it so there would be a pin for each column and a pin for each row. With this, we are able to turn 64 pins into just 16 (8 rows + 8 columns). 

After inputing our moves using the buttons that information will be sent to [[Raspberry Pi|Raspberry Pi Insights]], and it is in there that the engine of all the operations will be running. So, it is Raspberry Pi that will deal with stuff like checking if a move is valid, evaluating the chess position, get best moves in a certain position, etc.

Now for the [[Android (Web App) |Web App]], we are using it as a mean to display our WA (Web App). Through the phone we are able to connect to raspberry and do things like: starting a game, choosing the color you want to play, choose the piece you want when promoting a pawn, save games, specific board positions and evaluate them.

## Development state

At this point we managed to implement everything we had in vision, other from the limitations we had with hardware. This problems are described in the [report](https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/report.pdf).
This was our idealized schedule at the beginning: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/59899809/172205578-71111fe3-be34-4624-b542-6fbef1c94c69.PNG" alt="Gaant Diagram"/>
</p>

We had a delay with the arrival of the material so the hardware implementation got a little bit delayed but we managed to keep developing everything software related by testing with hardware simulators. 
So by knowing that we wouldn't be able to fully build the hardware part we still built everything to work as it was complete. For testing, since we physically only have two rows of buttons, we can change the wires placement to one that it accesses the row/column we need. Also another method we used for testing is by saving specific board positions that allow us to show everything is actually working. For example, we can put a pawn in the second row ready to promote and with this we can test the promotion pop up in the Android using the buttons we have.   

## Documentation for the different modules/components:

The documentation for the different modules of this project can be found in this adjacent wiki pages:

- [[Arduino]] 
- [[Raspberry Pi|Raspberry Pi Insights]]
    - [[Android (Web App) |Web App]]
    - [[Chess game management]]

## Project contributors 

Project developed by: 
[Miquel Julia](https://github.com/xXIty), [Diogo Costa Vale](https://github.com/Diogo-Vale), [Marc Clascà Ramírez](https://github.com/clasqui), [Jordi Aguilar](https://github.com/dhap0) and [José Gabriel Cruz Almeida](https://github.com/DigaDiga)

  
  

