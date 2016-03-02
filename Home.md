Welcome to the HT1632 wiki!

The primary purpose of this library is to solve a problem with libraries that work with some other HT1632 based displays. The problem is that the LED modules on the JY-MCU PRO 3208 are physically rotated 90 degrees clockwise with respect to the internal format of the HT1632 internal RAM buffer.

It provides basic pixel setting methods, as well as text and numeric display. A simplified approach has been taken, both to speed development, and also because the limited number of pixels makes more advanced graphics functions less useful.

The library on which this was based, included highly optimized routines for scrolling and so on, that would need to be re-written from scratch due to the rotation. It also lacked simple set and clear pixel functions. So it was only possible to keep the very basic HT1632 control functions from it.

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
Note that most of the graphics commands only modify the buffer, and there is no effect on the display until the render() method is called. This is done to minimize the number of memory-to-display transfers, which are relatively slow. In future, it might be possible to address 4 bits at one time in the display, but the weird orientation of the LED modules makes that difficult, thus it is a work in progress.

The orientation of pixels is an X,Y matrix where 0,0 are the upper leftmost pixel coordinates, and 31,7 are the lower rightmost pixel coordinates.

The format of the memory buffer is a series of bytes corresponding to one byte per column, where the leftmost column is byte 0. The low bit is at the top and the high bit at the bottom of the display matrix. This is only important to know if you are using bit blitting or custom character sets.

***
## void begin(uint8_t CS, uint8_t WR, uint8_t DATA)
initialize the display using 3 control pins. These correspond to the CS, WR, and DATA pins of the HT1632 that appear as MOSI, MISO and SCK on the ICSP connector of the JY-MCU module.
## void render()
Draw the contents of memory buffer. Low level graphics operations don't write directly to the screen, but to a buffer. render() must be called to display the buffer. There are two exceptions to this, printString() and printNum(). These call render() internally.
## void fill()
Turn all pixels on.
## void clear()
Turn all pixels off.
## void setPixel(uint8_t x, uint8_t y)
turn on a pixel at location x,y
## void clearPixel(uint8_t x, uint8_t y)
turn off a pixel at location x,y
## void writePixel(uint8_t x, uint8_t y, uint8_t val)
write a binary value to location x,y
## void writeChar(byte pos, byte val, byte cols)
Raw character write allows fine control of X position by column and number of columns to write.
## void printChar(byte pos, byte val)
Print a character to one of the four line positions
## void printString(const char* str)
Print a standard null terminated C string to the display. Calls render().
## void printNum(long val, byte base, bool leading)
Print the number given by value **val**, right justified. Print a minus sign if the number is negative. Numeric base given by **base**, but bases over 10 are not yet supported. leading zeroes are printed if leading is true. Calls render().
## void setDisplayColumn(byte pos, byte val)
Set the column at position **pos** to 8 bit value **val**. Low bits are at the top, high bits at the bottom.
## void drawImage(*source_image, width, height, x, y, offset)
bit blit from memory to the display

***
