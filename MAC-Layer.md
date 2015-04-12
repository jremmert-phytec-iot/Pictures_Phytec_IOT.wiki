# 802.15.4 compatible MAC layer

## Components
### Needed for minimal configuration:
Basic implementation of the superframe structure.
- contention free period (CFP) ()
- contention access period (CAP)

Implementation of mac commands to tell other devices timing parameters (superframe duration)

### Different frame types (Assigned based on Frame Control Field)
- Beacon
- Data
- Acknowledgment (Handled by the driver entity or directly in HW)
- MAC command

# How to handle MAC commands?
As upper layer are not interested in MAC commands, these received packets should not be passed to the upper layer. This is already implemented in the ng_nomac layer.

### Optional implementation

## Building the IEEE802.15.4 Header
- Where to build it? In the device Driver or MAC layer?
- Packet building depends on on frame type

## Timer:
- 32 Khz timer for waking the device up from sleep mode for beacon listening
- use higher resolution timer for intra frame timing
Timestamp:

## Variables
Where to store the state
