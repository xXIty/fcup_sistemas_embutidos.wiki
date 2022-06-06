# Chess game management
This part of the software stack runs on the Raspberry Pi.  It is the main point of coordination between the hardware interface and the web application, and is also the software that checks the validity of the game state, as it makes use of a library to know chess rules.

The tasks of this set of scripts are:
1. Listening for input from the Arduino regarding button press
2. Sending signals to Arduino regarding validity of moves
3. Managing the state of the match, with validity check for chess rules and match end causes.
4. Listening for changes on the game being played from the web application
5. Evaluating the different match states with the Stockfish engine

Because the evaluation of a chess match can be a computational intensive process, and we need all other tasks to run constantly, we divided these tasks in two scripts, 1-4 in one and the evaluation (5) in another. This way the evaluation part can run standalone as a different process without blocking the game management.

The two scripts can be found in the path `rpi/engine/`.

## Basic program flow
The main program state machine can be seen in the figure below.  It starts waiting for a signal from the web application when the user wants to start a match.

## Connection with the Arduino


<p align="center">
<img src="https://user-images.githubusercontent.com/55751459/172214378-15c02c00-1bc3-4922-9a1f-77dd06ce7758.png" width=35% height=35%>
</p>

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



