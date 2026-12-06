# comp120-simonsaysarduino

<img width="1287" height="855" alt="image" src="https://github.com/user-attachments/assets/05cc99e1-b132-4f03-9e8e-b643112e6d97" />

# Arduino Memory Game - Read me written by ChatGPT

A Simon Says-style memory game built using an Arduino Uno, two LEDs, two push buttons, and a piezo buzzer. The objective is to memorize a sequence of flashing LEDs and reproduce it in the correct order using the corresponding buttons.

**Authors:** Paul, Lucas, and Loic  
**Date:** November 21, 2026  
**Programming language:** C++ (Arduino)

## How the Game Works

1. The Arduino displays a sequence using the left and right LEDs.
2. The player repeats the sequence by pressing the corresponding buttons.
3. The player has five seconds to initiate each button press.
4. If the sequence is correct, a success sound plays and a random left or right move is added to the sequence.
5. If the player presses the wrong button or runs out of time, a game-over sound plays and the game resets to Level 1.

The Serial Monitor displays the current level, LED sequence, player inputs, and game results.

## Components

- 1 Arduino Uno
- 1 breadboard
- 2 gameplay LEDs
- 2 push buttons
- 4 resistors (2 for the gameplay LEDs and 2 pull-down resistors for the buttons)
- 1 piezo buzzer
- Jumper wires
- 1 USB cable

The supplied circuit diagram also shows an additional LED that is not independently controlled by the code.

## Circuit Diagram

![Arduino memory game circuit diagram](image.webp)

### Pin Connections

| Component | Arduino pin |
| --- | --- |
| Right LED | Digital 11 |
| Left LED | Digital 10 |
| Right button | Digital 13 |
| Left button | Digital 12 |
| Piezo buzzer | Digital 7 |
| Breadboard power rail | 5V |
| Breadboard ground rail | GND |

The buttons are configured as `INPUT` and use external pull-down resistors, so a pressed button reads `HIGH`.

## Code Structure

| Function | Purpose |
| --- | --- |
| `setup()` | Configures the pins, starts serial communication, and initializes the random number generator. |
| `playSound()` | Plays sounds for button presses, LED flashes, correct sequences, and game over. |
| `getUserInput()` | Reads the player's button press and checks for a five-second timeout. |
| `playerMove()` | Compares each player input with the stored sequence and updates the level. |
| `displayseq()` | Displays the sequence through the LEDs and Serial Monitor. |
| `nextLevel()` | Randomly selects a left or right move for the final position of the current level. |
| `loop()` | Repeats the main game process. |

## How to Run

1. Assemble the circuit using the diagram and pin connections above.
2. Connect the Arduino Uno to a computer using a USB cable.
3. Open the C++ sketch in the Arduino IDE.
4. Select **Arduino Uno** and the appropriate port.
5. Upload the sketch.
6. Open the Serial Monitor at **9600 baud** to view the game information.
7. Watch the LED sequence and repeat it using the buttons.

No additional Arduino libraries are required.

## Current Limitations

- The supplied code initializes `level` to `6`, but only the first sequence element is initialized to a valid move (`L`). The first round cannot be completed correctly as written. Changing the starting level to `1` allows the game to begin with the initialized sequence.
- The sequence array has a capacity of 50 moves, but the code does not prevent the level from exceeding this limit.
- A startup sound is planned but has not yet been implemented.
- The five-second timeout applies to waiting for a button press, not to waiting for its release.

These notes describe the supplied code as written; the sketch has not been modified or tested on physical hardware.
