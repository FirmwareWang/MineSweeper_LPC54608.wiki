# The Plan of the Project

## Layout

1. Initiate mine map
2. show it on the LCD
3. waiting for a touch event
4. handle the touch event
5. show changes
6. when game over, restart by touching screen with any area

## Components 

* Input: touch screen
* Output: LCD
* Schedule: FreeRTOS

## Test and verify the feasibility

### 1. Touch Screen

* Whether a finger touch will trigger the interrupt
* How To get the position of touching
* Whether the multi-touch will be supported by 54608

### 2. LCD

* How to show a simple line
* Is there any refresh Freq required