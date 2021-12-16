# Touchpad Simon Says
<p><strong>Team Members: Benjamin Hyun Sim and Minuk Lee</strong></p>
<p><strong>Georgia Institute of Technology</strong></p>
<p>Watch our project demonstration here!</p>

Demonstration Video: [https://youtu.be/ZLbeVJTuZow](https://youtu.be/ZLbeVJTuZow)

## Table of Content
* [Project Idea](https://github.com/mlee687/Touchpad-Simon-Says/wiki#project-idea)
* [Parts List](https://github.com/mlee687/Touchpad-Simon-Says/wiki#parts-list)
* [Hardware setup](https://github.com/mlee687/Touchpad-Simon-Says/wiki#Hardware-setup)
* [Source Code](https://github.com/mlee687/Touchpad-Simon-Says/wiki#source-code)
* [Future Direction](https://github.com/mlee687/Touchpad-Simon-Says/wiki#future-diretion)

## Project Idea

![device](https://github.com/mlee687/Touchpad-Simon-Says/blob/main/device.png)
![turnon](https://github.com/mlee687/Touchpad-Simon-Says/blob/main/turnon.png)

## Parts List
* Mbed LPC1768, [https://www.sparkfun.com/products/9564](https://www.sparkfun.com/products/9564) 
* Speaker, [https://www.sparkfun.com/products/9151](https://www.sparkfun.com/products/9151)
* TFT LCD with touchscreen ILI9341, [https://www.adafruit.com/product/1770](https://www.adafruit.com/product/1770)
* Capacitive touchpad MPR121, [https://www.sparkfun.com/products/retired/12017](https://www.sparkfun.com/products/retired/12017)
* Transistor: 2N3904, [https://www.sparkfun.com/products/521](https://www.sparkfun.com/products/521)
* Resistors: 330ohm, [ https://www.sparkfun.com/products/14490]( https://www.sparkfun.com/products/14490)
* Resistors: 4.7kohm, [https://www.adafruit.com/product/2783](https://www.adafruit.com/product/2783https://www.adafruit.com/product/2783)

## Hardware setup
![Pinout](https://github.com/mlee687/Touchpad-Simon-Says/blob/main/harware%20pinout.png)
![Speaker Setup](https://github.com/mlee687/Touchpad-Simon-Says/blob/main/speaker.png)

## Source Code
Every source code is in "<>code" section of this repository. You can run your own by importing the repository in your MBed Compiler. Don't forget to include all necessary libraries.

## Future Direction and Goals
<p>For the purposes of this project, we were able to implement existing knowledge that was learned throughout the semester, such as the speaker and capacitive touchpad. In addition, we were able to expand our knowledge of MBed and similar hardware features in order to utilize different libraries, functions, and tools such as the larger 3.5" LCD screen.</p>
<p>In addition, for future implementations, we hope to include a changing seed value for the random number generation function. As a result, we would be able to have different touchpad sequences for each round of games. Currently, the seed is at a constant default value, and the game repeats itself in an identical manner.</p>
<p>Also, we would like to utilize the SD card reader and a higher quality speaker and amplifier in order to continuously play music throughout the duration of the game. Currently, we are using hard-coded frequencies and note durations in order to play the intro and outro music. However, utilizing the SD card reader and higher quality speaker would allow us to play audio files of popular music to make the overall gaming experience seem more appealing.</p>
<p>Finally, we would like to utilize the full functionality of the larger LCD screen and implement a touchscreen user-input method. As a result, the user would have the option to play the game directly onto the touchscreen. However, due to lack of documentation and being unable to identify the proper libraries, this function was currently not feasible.</p>