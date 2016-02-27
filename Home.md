Welcome to the HT1632 wiki!

The primary purpose of this library is to solve a problem with libraries that work with some other HT1632 based displays. The problem is that the LED modules on the JY-MCU PRO 3208 are physically rotated 90 degrees clockwise with respect to the internal format of the HT1632 internal RAM buffer.

It provides basic pixel setting methods, as well as text and numeric display. A simplified approach has been taken, both to speed development, and also because the limited number of pixels makes more advanced graphics functions less useful.

Hardware:

JY-MCU PRO 3208 module:

Note, this is for the PRO module. It is not tested on the earlier version.

For this application, the onboard AVR on the display is disabled
by connecting a jumper from the <reset> pin on the display ICSP
connector to an adjacent ground (on the display power connector).
This enables a connection to the HT1632 display driver on the
same connector as follows:

Arduino | display
------- | -------
   GND   |   GND
   VCC   |   VCC
   "CS"  |   MOSI
   "WR"  |   MISO
   "DATA" |  SCK

The CS, WR, and DATA pins can be assigned to any digital pins
or analog pins configured for digital I/O
on the Arduino. Example: CS=D7, WR=D8, DATA=D6 are
convenient because they are all on the ICSP connector of the UNO.
***
# Class Methods:

***
## void begin(uint8_t CS, uint8_t WR, uint8_t DATA)
initialize the display using 3 control pins. These correspond to the CS, WR, and DATA pins of the HT1632 that appear on the ICSP connector of the JY-MCU module.
## void drawImage(*source_image, width, height, x, y, offset)
bit blit from memory to the display
## void setPixel(uint8_t x, uint8_t y)
turn on a pixel at location x,y
## void clearPixel(uint8_t x, uint8_t y)
turn off a pixel at location x,y
## void writePixel(uint8_t x, uint8_t y, uint8_t val)
write a binary value to location x,y
## void writeChar(byte pos, byte val, byte cols)
raw character write allows fine control of X position by column and number of columns to write
## void printChar(byte pos, byte val)
print a character to one of the four line positions

