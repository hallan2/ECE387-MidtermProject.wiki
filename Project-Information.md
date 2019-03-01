Heart Rate Monitor Chip

This is an Arduino Uno Microcontroller project using the MAXREFDES117# heart-rate and pulse-oximetry monitor board. This board includes the MAX30102 chip with integrated red and IR LEDS for both heart-rate and SpO2 detection. The board can be used with virtually any microcontroller that has I2C interface.

The board, which is from Maxim Integrated, came with an example C source code for Arduino and mbed platforms. I used the Arduino reference code as a base and modified it to fit my project. This code included the algorithm to calculate heart-rate and SpO2 based on the IR and red LEDs in the MAX30102 chip. The original source code can be found at https://github.com/MaximIntegratedRefDesTeam/RD117_ARDUINO/

The MAXREFDES117# works by measuring the red light absorption when you place a finger or earlobe on the sensor. The more light absorbed indicates that there is more blood flowing. More blood flows through our body when our heart beats and decreases in between beats. The algorithm takes in the IR and Red LED readings and determines how many times your heart beats per minute.

In addition to the MAXREFDES117# board I also used an Arduino Liquid Crystal Display. I used a 16x2 LCD. I first used the Arduino "Hello World!" LCD example as a reference for my circuit and code. I then modified the code to print out the phrase "Heart Rate:" on the top line and then the heart rate value from the serial monitor followed by "BPM" on the bottom line. By adding the LCD to my circuit I was able to better display the calculated heart-rate values.

