This part of the software stack runs on the Raspberry Pi.  It is the main point of coordination between the hardware interface and the web application, and is also the software that checks the validity of the game state, as it makes use of a library to know chess rules.

The tasks of this set of scripts are:
1. Listening for input from the Arduino regarding button press
2. Sending signals to Arduino regarding validity of moves
3. Managing the state of the match, with validity check for chess rules and match end causes.
4. Listening for changes on the game being played from the web application
5. Evaluating the different match states with the Stockfish engine

Because the evaluation of a chess match can be a computational intensive process, and we need all other tasks to run constantly, we divided these tasks in two scripts, 1-4 in one and the evaluation (5) in another. This way the evaluation part can run standalone as a different process without blocking the game management.

The two scripts can be found in the path `rpi/engine/`.

## Management of the UART port
The UART port of the Raspberry is used to:
- Receive information about the buttons pressed in the board and 
- Send LEDs configurations for the board.

Moreover, the device connected to the other end of the UART channel is the Arduino which is in charge of all the chess board hardware. For more information about LED configurations and data mappings visit the [[Arduino]] page.

The UART port is handled from the raspberry side in order to construct moves. The procedure to build moves with the data received from the UART can be represented with the following flow diagram.

<p align="center">
<img src="https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/images/rpi_uart_flow_diagram.png?raw=true" width=40% height=40%>
</p>

It is worth noticing that after this process has finished, the program checks weather the move is valid and sends through the UART the corresponding LED configuration (green for valid move and red for an invalid move).

## Evaluation
This is the part that runs on a standalone script, called `eval.py`.  It makes use of the same `chess` library combined with the Stockfish engine.  We explain below how it is compiled to run on the Raspberry Pi.

### Stockfish
To get the stockfish engine running on the raspberry we compiled it from source.  Although linux binaries for ARM architecture were available, we wanted to make sure that stockfish uses the processor's SIMD instructions in order to tune the binary.
```
wget https://github.com/official-stockfish/Stockfish/archive/refs/tags/sf_15.zip
cd src
make help
make -j build ARCH=armv8
```



