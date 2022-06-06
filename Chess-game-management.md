This part of the software stack runs on the Raspberry Pi.  It is the main point of coordination between the hardware interface and the web application, and is also the software that checks the validity of the game state, as it makes use of a library to know chess rules.

The tasks are devided into two concurrent programs:
1. Program in charge of maintaining the game play.
    1. Use the UART port to communicate with the chess board hardware.
    1. Use a named pipe to communicate the state of the game.
    1. Update the database with the development of the game.
1. A program that queries the database and evaluates chess game positions.

The reason to perform the evaluation in a separate process is that it can be a computationally intensive process, and we need all other tasks to run at all time. This way the evaluation part can run standalone as a different process without blocking the game management.

The two scripts can be found in the path `rpi/engine/`.

## Game play program
As explained, this program maintains the game play state.

### Use of the Named Pipe
The named pipe is always used for reading. There are two use cases that use the pipe. These are:
- If no game is being played the programs blocks until the web application indicates through the pipe that a game is being played
- If the program indicated that a game is in the middle of a pawn promotion it uses the pipe to receive the users piece choice.

The encodings of the pieces are the following letters:
- n: Knight
- q: Queen
- b: Bishop
- r: Rook


### Management of the UART port
The UART port of the Raspberry is used to:
- Receive information about the buttons pressed in the board and 
- Send LEDs configurations for the board.

Moreover, the device connected to the other end of the UART channel is the Arduino which is in charge of all the chess board hardware. For more information about LED configurations and data mappings visit the [[Arduino]] page.

The UART port is handled from the raspberry side in order to construct moves. The procedure to build moves with the data received from the UART can be represented with the following flow diagram.

<p align="center">
<img src="https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/images/rpi_uart_flow_diagram.png?raw=true" width=40% height=40%>
</p>

It is worth noticing that after this process has finished, the program checks weather the move is valid and sends through the UART the corresponding LED configuration (green for valid move and red for an invalid move).

## Evaluation program
This is the part that runs on a standalone script, called `eval.py`.  It makes use of the same `chess` library combined with the Stockfish engine.  We explain below how it is compiled to run on the Raspberry Pi.

### Stockfish
To get the stockfish engine running on the raspberry we compiled it from source.  Although linux binaries for ARM architecture were available, we wanted to make sure that stockfish uses the processor's SIMD instructions in order to tune the binary.
```
wget https://github.com/official-stockfish/Stockfish/archive/refs/tags/sf_15.zip
cd src
make help
make -j build ARCH=armv7-neon
```



