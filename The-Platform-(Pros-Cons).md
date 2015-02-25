# What it offers
* small (when used w/o breakout)
* high power (dual-core x86 Atom @ 500mhz)
* x86 architecture (no need to compile for ARM)
* Integrated Wifi and BLE
* Boatload of memory (1GB)

# What it doesn't offer
* Ease of entry
* HDMI or video output

tl;dr, the Edison seems very much developed as an IoT platform for connecting physical things to data from the outside world, whether it be other physical inputs (by virtue of the GPIO pins), or data from the internet (WiFi) or bluetooth.

# Recommended use-case(s)
The Edison does succeed in integrating an x86 SoC, microcontroller, Wifi, and BLE on to a small board that (when not attached to the Arduino-style breakout board) is about the same size as a Teensy microcontroller and RedBearLabs BLE module.

However, it falls short in terms of ease of entry, and some/many tasks may take some wrangling with what is currently a disorganized and poorly documented platform. For rapid prototyping of ideas, it is not the best option.

However, for further iterations of prototypes that require a small footprint with the high-level processing of a linux-based system, Wifi and BLE input/output, and physical interaction, the Edison is a highly viable option.

In short, for first-stage prototyping it is not the quickest or most powerful option, but it does offer a small form factor and low power draw, which make it enticing for further rounds of prototypes that move from 'works like' to 'looks like\works like'. This sentiment is echoed in [this review of the platform](http://blog.dimitridiakopoulos.com/2014/09/10/hands-on-intel-edison/).

**Areas where it would shine**
* High-powered connected wearables
* Modular objects (one edison per module)
* Scale (can be embedded in production)
* Complex IoT objects where size is important
