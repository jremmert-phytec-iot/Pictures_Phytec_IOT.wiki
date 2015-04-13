# 802.15.4 compatible MAC layer

## Components
### Needed for minimal configuration:
Basic implementation of the superframe structure.
- contention free period (CFP)
- Slotted CSMA
- 32 Khz timer if to wake up for Beacons
- Timestamping ?: To synchronize to superframe structure (intra frame)
- Higher resolution for intra frame sync

### Slotted CSMA:
[Link1](http://www.prismmodelchecker.org/casestudies/zigbee.php),
[Link2](http://www.open-zb.net/publications/WFCS2006.pdf); Access channel when :
 1. Start af backoff period boundary (Slot length: 160µs?)
 2. (two CCAs, frame transmission, and acknowledgement) can be completed at least one interframe space (IFS) period before the end of the CAP.
 3. two CCAs, each starting at the beginning of a backoff period

### Directions of Data transfer
Data transfer to a coordinator
 1. Device waits for beacon
 2. Device synchronizes to superframe structure
 3. Devices sends data at appropriate time
 4. Opt: Ack

Data transfer from a coordinator
 1. Coordinator indicates pending message in beacon (add address to pending address field)
 2. Device sends a Data request command to coordinator
 3. Coordinator sends data to device
 4. opt: Ack
 5. Coordinator removes pending message in beacon
Implementation of mac commands to tell other devices timing parameters (superframe duration)

### Different frame types (Assigned based on Frame Control Field)
- Beacon
- Data
- Acknowledgment (Handled by the driver entity or directly in HW)
- MAC command

### How to handle MAC commands?
As upper layer are not interested in MAC commands, these received packets should not be passed to the upper layer. This is already implemented in the ng_nomac layer.

### Optional implementation
- Peer-to-peer data transfers
- contention access period (CAP)
- GTS

## Building the IEEE802.15.4 Header
- Where to build it? In the device Driver or MAC layer?
- Packet building depends on on frame type

## Timer:
- 32 Khz timer for waking the device up from sleep mode for beacon listening
- Super frame synchronization (intra frame): Higher resolution timer

## Variables
Where to store the state

## Open topics
### How to handle messages from the driver to the mac-layer
 1. Use other thread blocking mechanism than thread-message, as this mechanism is already used for upper layer
 2. Check the implementation status of the multiple endpoint messaging api
 3. Perform CSMA in driver and make set->option->trigger_tx blocking (Linux kernel)
  - If CSMA fails, MAC layer has to be informed about that to skip ack.
  - IF CSMA fails, packet is silently dropped

## Header building facility
Where and how to build the header? In driver or in 

## We have the same problem in wait for ACK

## Proposal
Do it like the linux kernel; implement CSMA and Ack in the device driver. There are several reasons for that:
 1. Very hardware dependant code.
  * AT86rfxxx: All necessary components in HW (CSMA_before_tx..., slottet CSMA, maxCSMA_retries, maxFrame_retries, maxBE...)
  * KW2XRF: Some necessary components in HW (CSMA_before_tx, slottet CSMA)
  * some other radios: Do everything manually
 2. Completely avoid the messaging issue!

Variables: backoff_exponent, max_csma_backoffs, max_frame_retries, (opt) cca_mode:
 1. Attach to kw2xrf_t (ng_netdev)
 2. Implement set methods in the driver (linux kernel)