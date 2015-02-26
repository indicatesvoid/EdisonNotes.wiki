There is a great getting started guide for the mini (non Arduino-compatible) breakout board available [here](http://blog.microcasts.tv/2014/10/16/edison-mini-breakout-the-real-getting-started-guide) that covers options for powering the board, what the jumpers do, and general Edison setup.

There is also a [handy instructable](http://www.instructables.com/id/Bike-Buddy/?ALLSTEPS) that covers some useful tips and practices for using the mini breakout.

The mini break out breaks out to 4 rows of 14 pins. There is no spacing between these four rows to accommodate for bridging the valley on a standard breadboard. There is a [more breadboard-friendly header configuration](https://communities.intel.com/docs/DOC-23425) that only breaks out commonly used pins and is more breadboard compatible.

It might also prove helpful to purchase [this GPIO breakout](https://www.sparkfun.com/products/13038) from sparkfun, which breaks out the board's power rails and GPIO pins into a more breadboard-friendly form factor and level shifts the Edison's 1.8v logic up to a more standard 3.3v logic.

There is also [a bidirectional level shifter](http://sfe.io/p11771) sold by sparkfun that has been recommended for use with the Edison and can shift effectively between 1.8v and up to 5v in both directions (SPI safe, but will not work with i2c). If i2c is needed, [Adafruit sells a level shifter](http://www.adafruit.com/products/757?&main_page=product_info&products_id=757) that will shift between 1.8v and up to 10v (but is a bit slower when it comes to fast data transmission).

# Pinouts
There is a pinout for the mini breakout available on the board's [hardware guide](http://download.intel.com/support/edison/sb/edisonbreakout_hg_331190006.pdf) (PDF) from Intel, and a mapping between these pins and the pin number for use with the MRAA library [here](https://github.com/intel-iot-devkit/mraa/blob/master/docs/edison.md).

