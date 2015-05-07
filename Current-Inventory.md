Table of on-hand or ordered parts for group use. Full details of purchases will be located in a separate spreadsheet.

| Item | Part No. / Version | Description | Current Location |
|------|--------------------|-------------|------------------|
| Raspberry Pi | [Pi 1 Model B](http://www.raspberrypi.org/products/model-b/) | Development SBC | LID Space Locker |
| Intel Galileo | [Galileo Gen 1](http://www.intel.com/content/www/us/en/embedded/products/galileo/galileo-g1-product-brief.html) | Development SBC | LID Space Locker |
| BeagleBone | [BeagleBone Black](http://beagleboard.org/black) | Development SBC | Greg / LID Locker |
| BeagleBone | [BeagleBone Black](http://beagleboard.org/black) | Development SBC | Tyler / LID Locker |
| BeagleBone | [BeagleBone Black](http://beagleboard.org/black) | Development SBC | Jacob / LID Locker |
| ATtiny45 | [ATTINY45-20PU](http://www.digikey.com/product-search/en?KeyWords=ATTINY45-20PU&WT.z_header=search_go) | uC with 6 I/O pins DIP | Greg / LID Locker |
| ATtiny4313* | [ATTINY4313-PU](http://www.digikey.com/product-detail/en/ATTINY4313-PU/ATTINY4313-PU-ND/2271083) | uC with 18 I/O pins DIP | Greg / LID Locker |
| ATtiny461V** | [ATTINY461V-PU](http://www.atmel.com/Images/Atmel-2588-8-bit-AVR-Microcontrollers-tinyAVR-ATtiny261-ATtiny461-ATtiny861_Datasheet.pdf) | uC with 18 I/O pins DIP | Greg / LID Locker |
| ATtiny461a** | [ATTINY461A-PU](http://www.atmel.com/images/doc8197.pdf) | uC with 18 I/O pins DIP | Greg / LID Locker 
| ATtiny85 | [ATTINY85-20SU](http://www.mouser.com/ProductDetail/Atmel/ATtiny85-20SU/?qs=sGAEpiMZZMs0L%252b%252bydDbPCh5DOVg%252biUnV11OFai63pn4%3d) | uC with 6 I/O pins SMD | Jacob/LID |

*ATtiny4313 functionally identical to ATtiny2313A (shares the same datasheet). Unlike the 2313A, it is supported by `avr-dude`.

** ATtiny461V functionally identical to ATtiny461 (shares the same datasheet). Unlike the ATtiny461a, it *should be* supported by `avr-dude`. Will try to modify `avrdude.conf` file to accept ATtiny461a as it is the lower power version and likely (hopefully) the final selection. 