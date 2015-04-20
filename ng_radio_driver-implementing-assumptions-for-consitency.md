# Assumptions when implementing a radio-driver for the ng_netdev interface

## Problem
Every driver should have consistent behaviour. 
### Definition
Meaning for each state: 
 - IDLE: Ready for receive, Receiver on
 - SLEEP: Radio sleeping, Receiver off

### Consistend definitions
 - State after Initialization: IDLE
 - HW-address initialization: 