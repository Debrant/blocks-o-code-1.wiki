### Meeting 2/8/15
@LID Space - Greg, Jacob, Nathan, Tyler

* No meeting with Dr. Kravitz this week
* Document drafting updates
    * Proposal update from Tyler - proposed solutions look good, need pitfalls and mitigation strategies:

| Pitfall | Mitigation |
|---------|------------|
|Seriously Prohibitively Issues | “Tray” implementation |
| Bounce / Bit-drift / Clock Skew | Slow down, Error detection/correction |
| Bus speed too slow, arbitration overload, crosstalk | Try other modes of communication - full-daisy or line-start blocks as hubs |
| Infinite looping in user-software | Multi-threaded execution |
| Block enclosure fitting, Magnetic interference | Exposed connectors if necessary |
| etc. | etc. |
* New tickets this week:
    * Final document revisions
    * Continued global and local communications prototyping
* For next week: 
    * Output blocks
    * Physical block connections
    * Main board programming - unix-style encapsulation
    * Tyler to take notes