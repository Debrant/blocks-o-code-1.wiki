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
| Button | 0.50 | 12.50 |
| Touch sensor | 0.75 | 18.75 |
| Switch | 0.25 | 6.25 |
| Accelerometer | 0.75 | 18.75 |
| Temperature | 0.25 | 6.25 |
| Microphone | 1.00 | 25.00 |
| Photosensor | 1.00 | 25.00 |
| Rotary Potentiometer | 0.75 | 18.75 |
| Flex-sensor | | |
| Range-finder | | |
| Camera | | |
|----|----|----|

###Outputs
####Standard Blocks
Basic output has been presumed to show some calculated result:
* LCD Screen

####Actuator Blocks
Other output blocks can also provide additional interactivity for student engagement. 
* LCD Screen
* OLED Screen
* Color LEDs
    * As their own independent output block
    * To denote successful inter-block connection
    * As an error indicator (assumes processor can push state back up to the block)
* Speaker
* 7-segment
* RGB Blocks
* Vibration
* Motor / Servo
* Other signaling:
    * RC Car?
    * IR Messaging?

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