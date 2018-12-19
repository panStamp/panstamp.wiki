Timers are particularly useful when a trigger, independent of the CPU, is needed in order to precisely time certain events. These events could be pulses, signals, delays or interrupts. There are currently 2 available timers on the CC430 MCU that are: Timer_0 and Timer_1.


Timer_1, provided by the "timer1a0.h" library contains the following instructions:

`timer1a0.start(milisec);` //"millisec" are how many milliseconds (up to 2000) until the timer triggers

`timer1a0.attachInterrupt(isrTimer);` //triggers isrTimer function interrupt when the timer reached millisec

`timer1a0.stop();` //halts the timer