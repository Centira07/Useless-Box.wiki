This section will be describing the basic connection each part will have to the Arduino and the basic coding that will make sure each part is working.
## Toggle Switch
In the video below the toggle switch is connected to digital pin 6, the yellow LED is connected to digital pin 5, the green LED is connected to digital pin 4. The toggle switch corresponds to a high and low state depending on its position. When the switch is in a high state the green light will be on and the yellow light will be off. When the switch is in a low state the green light will be off and the yellow light will be on.

Video: https://youtube.com/shorts/3jM3AZSkW6E
## Servo Motors
In the video below the first servo is attached to digital pin 4 and the second servo is attached to digital pin 5. Both servo motors will go from 0 to 180 degrees and then back to 0 degrees with 1 hundredth of a second between each degree.

Video: https://youtube.com/shorts/xnWGHY5tXF8?feature=share
## LCD
In the video below the SCL pin of the I2C is connected to analog pin 5 and the SDA pin is connected to analog pin 4. The LCD is set up to the address 0x27. Once the LCD is initialized the backlight will also be turned on. The LCD will the set the cursor at row 0 and column 0 on the LCD and print "Testing:", then it will set the cursor at row 1 and column 0 and print "I am working".

Video: https://youtube.com/shorts/E848k2JvTCo?feature=share
## Project Testing
In the video below the first servo is attached to digital pin 4, the second servo is attached to digital pin 5 and the toggle switch is connected to analog pin 3. When the toggle switch is in a high state the first servo goes from 90 degrees to 180 degrees and then back to 90 degrees with a delay of 1 second. The LCD with then set its cursor to row 1 and column 1 and print "Switch works". When the toggle switch is in a low state the second servo motor will go from 90 to 180 degrees with a hundredth of a second between each degree and then back to 90 degrees. The LCD will then set its cursor to row 0 and column 1 and print "LCD works".

Video: https://www.youtube.com/shorts/oEPBjtkSsaY