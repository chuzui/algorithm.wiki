## Direct Connections

five problems
+ encoding
+ framing
+ error detection
+ reliable delivery
+ access mediation

device 

+ frequency: hertz
+ wavelength: the distancet between a pari of adjacent maxima or minima of a wave, measured in meters

frequency * wavelength = speed of light in copper
### encoding

problem: long sequences of 0s or 1s

### framing

Point-to-Point Protocol 

flag|address|control|protocol|payload|checksum|flag
-|-|-|-|-|-|-
8|8|8|16||16|8

+ flag: 01111110
+ address and control: default value
+ protocol: used for demultiplexing, it identifies the high level protocol, su as IP
+ payload: defalut 1500
+ checksum: 2 ro 4

### error detection

checksum

### Reliable Transmission

## Internetworking

### Switcher

a switch is  a multi-input, multi-output device that transfers from an input to one or more outputs

**Datagrams** (collectionless)

forwarding table(routing table)

Virtual Circuit Switching

VC table

+ virtual circuit identifier that uniquely identifies the connection at this switch
+ incoming interface 
+ outgoing interface
+ a potenitially different VCI the will be used for outgoing packets

If a packet arrives on the designated incoming interface and that
packet contains the designated VCI value in its header, then that packet should be sent out the specified outgoing
interface with the specified outgoing VCI value having been first placed in its header.


