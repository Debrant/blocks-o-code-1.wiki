[Meeting Particulars and Organization](Meeting_1Jan#Meeting Particulars and Organization)

* [Item 1](Meeting_1Jan#Item1)
* [Item2](Meeting_1Jan#Item2)
* [Item3](Meeting_1Jan#Item3)
* [Item4](Meeting_1Jan#Item4)
* [Item 5](Meeting_1Jan#Item5)
* [Item 6](Meeting_1Jan#Item6)
* [Item7](Meeting_1Jan#Item7)
* [Item8](Meeting_1Jan#item8)

### Meeting Particulars and Organization

**Core team in attendance**

* Nathan Bryant (_meeting chair_)
* Tyler Hart
* Jacob Mickiewicz
* Daniel Frister
* Greg Stromire

**Meeting organization**

* Item 1: A review of advisor feedback
* Item 2: Discussion of Project schedule
* Item 3: A consensus on documents, reviews, and submissions
* Item 4: A personal request from Mr. Hart
* Item 5: In depth review and additions to mapping blocks
* Item 6: Discussion of wheels and encoders as variable IDs
* Item 7: Revision 1 inclusions review
* Item 8: Task bidding and meeting close 

### Item1

The faculty advisor meeting on Friday January 30th, attended by Stromire and Bryant, was discussed with the following points of note.

* Kravitz would like to see a two sections added to the current **Proposal Draft** 
 * A section detailing our current envisioned solutions for the project, with details of the thought processes and discussion that preceded them
 * A section identifying the three most likely failure risks associated our current solution vectors
* Kravitz feedback on daisy chaining our block-chips

### Item2

The question was raised as to the best method of addressing potential changes to the schedule. In keeping with the desire for an organic team environment, it was decided that periodic schedule-review milestones should be included into the next draft of the schedule itself. Logically this will allow for changes to the planned schedule to be adapted as needed.

### Item3

A consensus was reached to add review tasks to the tickets available for bidding. Each document will then represent 3 tickets in total, the largest task being the creative task , followed by two smaller tasks, each representing a review of the main item by a separate team member. Additionally it was agreed upon that the team will rotate who chairs each meeting. Meeting chair will compile open issues that need addressing, lead the meeting, and take note. 

A basic template for meetings has also been decided. Meetings will begin the chair laying out known scheduled items and asking the team for any new item that might need addressing. First meeting items should be a review of the previous Friday's meeting with Mr. Kravitz, followed by a discussion of open issues. Meetings should end with task bidding and the generation of questions for the advisor.

### Item4

Mr. Hart has requested some cooperative work time to be scheduled on Tuesdays or Thursdays, for the purpose of maximizing productive time.  

### Item5

The largest block of time was spent addressing the most recent proposed solution for generating a mapping scheme for block layouts.  Best current scenarios plan on running IIC or SPI for communications to and from blocks. Additionally blocks will be connected in series along the x and y axis, allowing for the development of a coordinate system. 
 
### Item6

The team identified a potential solution for visual identification of blocks. The use of a rotary encoder or dial pot would, either by ADC or bin-read, specify a value to be relayed to control unit. On the surface a wheel with the printed values will be rotated into a viewing window, thereby relaying value to the user (see image).

![wheel](https://github.com/erebus-labs/blocks-o-code/blob/master/images/blockFace_with_wheel.png)

### Item7

Team wide consensus reached for rough inclusion into revision 1 of project prototypes. 

* Approximately 25, wheel ID'd blocks
* 2-3 dedicated outputs
 * block with light outputs
 * block with sound
 * block with stepper motor??
* Control block
 * rechargeable batteries 
 * interface to outputs
 * central processor
 * system memory

### Item8

End of meeting, coming tasks;

* begin template for purchase orders
* begin bill of materials
* revise and review
 * proposal
 * schedule
* create state diagram at block level 
