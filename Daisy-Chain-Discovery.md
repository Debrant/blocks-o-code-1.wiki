## Current Implementation - Build From Bottom Up (Rev 1)

**Here is a diagram of 5 blocks to show their connections**:
[[images/FiveBlockDiagram.png]]

**A gif animating a new block connection is shown below**:
[[images/NewBlock.gif]]

The steps are outlined here:
* For this, a new block is considered a slave and an existing block is considered a master.
* Though the lines `from_left` and `from_below` are typically inputs for a slave block, they are initialized as outputs to signal whichever block supplied it power (master from left or below).
* It cycles between `from_left` and `from_below` signals until a response is read on the `s_clk` and `s_di` lines.
* This initiates a custom handshake meant to filter noise and unintended signals.
* After the handshake has completed, the slave block receives its vector (through traditional software SPI).

**Finally, a timing diagram of that custom handshake**:
[[images/HandshakeDiagramUpdated.png]]
