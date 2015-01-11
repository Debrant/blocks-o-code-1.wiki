##User Interface

###Inputs
####Standard Blocks     
> The fundamental grammar should contain 7 types of blocks:
> * numbers (ints/doubles) – stringing these blocks together forms longer numbers [0,1,2,3,4,5]; [6,7,8,9,.]    
> * variables    
> * assignment operators (<-)    
>     * Confusion in novice algebra students arises when using = in programming e.g x = x +1;    
> algebraically this is not possible how can x take a value s.t. adding one is still the same value;
> x-x = 1 ; 0 = 1 ??    
> * simple binary operators (*,/,-,+,%?)    
> * equivalence operators (<,>,==, !=,<=,>=)
> * control block start/end
> * program start/end

####Sensor Blocks
These are possible input blocks to allow users to interact with the physical world for a more engaging experience. 

| Sensor | $ per Unit | $ per ~25 Pieces |
|--------|------------|------------------|
| Button | [0.50](http://www.digikey.com/product-search/en/switches/pushbutton-switches/1114209?k=button&ColumnSort=1000011) | 12.50 |
| Touch sensor | [0.75](http://www.digikey.com/product-search/en?FV=fff4001e%2Cfff8050d&k=capacitive+sensor&mnonly=0&newproducts=0&ColumnSort=1000011&page=1&stock=0&pbfree=0&rohs=0&quantity=&ptm=0&fid=0&pageSize=25) | 18.75 |
| Switch | [0.25](http://www.digikey.com/product-search/en/switches/slide-switches/1115393?k=switch) | 6.25 |
| Accelerometer | [0.75](http://www.digikey.com/product-search/en?FV=fff4001e%2Cfff80113&k=Accelerometer&mnonly=0&newproducts=0&ColumnSort=1000011&page=1&stock=0&pbfree=0&rohs=0&quantity=&ptm=0&fid=0&pageSize=25) | 18.75 |
| Temperature | [0.25](http://www.digikey.com/product-search/en/sensors-transducers/temperature-sensors-transducers/1966391?k=Temperature) | 6.25 |
| Microphone | [1.00](http://www.digikey.com/product-search/en/audio-products/microphones/720968?k=Microphone) | 25.00 |
| Photosensor | [1.00](http://www.digikey.com/product-search/en/sensors-transducers/optical-sensors-photo-detectors-logic-output/1967050?k=Photosensor) | 25.00 |
| Rotary Potentiometer | [0.75](http://www.digikey.com/product-search/en/potentiometers-variable-resistors/rotary-potentiometers-linear/262965/page/5?k=Rotary%20Potentiometer&ColumnSort=1000011) | 18.75 |
| Flex-sensor | [15.00](http://www.digikey.com/product-search/en/sensors-transducers/flex-sensors/1967267?k=Flex%20sensor) | 365.00 |
| Range-finder | [4.00](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#safe=off&tbm=shop&q=ultra+sonic+range+finder&spd=14966504278312560962) | 100.00 |
| Camera | [4.00](http://www.digikey.com/product-search/en/sensors-transducers/image-sensors-camera/1966754?k=camera) | 100.00 |

###Outputs
####Standard Blocks
Basic output has been presumed to show some calculated result:

| Sensor | $ per Unit | $ per ~25 Pieces |
|--------|------------|------------------|
| LCD Screen | [12.50](http://www.digikey.com/product-search/en?FV=fff40008%2Cfff80276&k=LCD&mnonly=0&newproducts=0&ColumnSort=1000011&page=1&stock=0&pbfree=0&rohs=0&quantity=&ptm=0&fid=0&pageSize=25) | 312.50 |

####Actuator Blocks
Other output blocks can also provide additional interactivity for student engagement. 

| Sensor | $ per Unit | $ per ~25 Pieces |
|--------|------------|------------------|
| LCD Screen | [12.50](http://www.digikey.com/product-search/en?FV=fff40008%2Cfff80276&k=LCD&mnonly=0&newproducts=0&ColumnSort=1000011&page=1&stock=0&pbfree=0&rohs=0&quantity=&ptm=0&fid=0&pageSize=25) | 312.50 |
| OLED Screen | [27.50](http://www.digikey.com/product-search/en?FV=fff40008%2Cfff80276%2C9800f1&k=LCD&mnonly=0&newproducts=0&ColumnSort=1000011&page=1&stock=0&pbfree=0&rohs=0&quantity=&ptm=0&fid=0&pageSize=25) | 687.50 |
| Color LEDs: | [0.05](http://www.digikey.com/product-search/en/optoelectronics/led-indication-discrete/524729?k=led) | 1.25 |
| As their own independent output block | | | 
| To denote successful inter-block connection | | |
| As an error indicator (assumes processor can push state back up to the block) | | |
| Speaker | [4.00](http://www.digikey.com/product-search/en/audio-products/speakers/720966?k=speaker) | 100.00 |
| 7-segment | [1.25](http://www.digikey.com/product-search/en/optoelectronics/display-modules-led-character-and-numeric/524324?k=7%20segment) | 31.25 |
| Vibration | [4.00](http://www.mouser.com/ProductDetail/Parallax/28821/?qs=qy7CnzY7nG5MydYurKy0xA%3D%3D&kpid=549771512&gclid=CjwKEAiA28ilBRCy5cXrgtfTxTISJABgX7E24niP1Cmv7cM2-_n48v4FvP-tX9lgoguCJh8OvUs0JxoCGMDw_wcB) | 100.00 |
| Motor / Servo | [13.00](http://www.digikey.com/product-search/en?FV=fff4000f%2Cfff80055&k=servo&mnonly=0&newproducts=0&ColumnSort=1000011&page=1&stock=0&pbfree=0&rohs=0&quantity=&ptm=0&fid=0&pageSize=25) | 325.00 |
|Other signaling: | ?? | ?? |
| RC Car? | | |
| IR Messaging? | | |
| Etc? | | |

###Layout
####"1-Dimensional"
Blocks are connected at left and right "terminals," aligned left, and read from top to bottom to construct a linear program flow.
#####Pros:
* Easy to implement
* Direct relation to contemporary programming
* Minimal processing complexity per block

#####Cons:
* Potentially unused connections (sides)
* May be misleading as it won't be a perfect translation

####"2-Dimensional"
Blocks can be connected at top, bottom, left, and right "terminals" of any given block, with top and bottom terminals acting as modifiers and left and right terminals acting as control flow to construct a tree-like program flow.
#####Pros:
* Allow for innovative / interesting programming conceptualization
* Use of almost all sides for each block

#####Cons:
* Difficult to define / implement
* Abstract relation to contemporary programming structure
* More processing complexity per block

### Other Notes:
* What happens when blocks break?
* Is the "program" executed continuously, or is there a "go" button?
* Does the _orientation_ of the full block system make a difference?
* "Recipes" - small projects that can be accomplished from standard block set (like an electronics kit) 
* What about loading / saving data? SD card?
    * Input / output files?
    * Complementary programs / components? (i.e. functions, modules, or libraries) 
        * Student-created
        * Developer-provided
    * Change block functionality / "re-flash" to new block type