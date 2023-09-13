# SNBmodules
150 TB in the underground after 100 seconds of recording, how to chip them out under the different SNB dataflow challenges ?

<p align="center"><img width="700" alt="SNB Sataflow design graph" src="https://github.com/DUNE-DAQ/snbmodules/assets/31961987/4f24e6bb-6b6a-4cd7-a396-ae017018dc94"></p>

# Requirements \:
* Speed
* Fully controllable transfers
* Get transfer information
* Modularity, can use multiple transfer implementation

Transfer requirements
* Pause / Resume
* Performance
* Rate limited
* Data integrity checking
* Many to One

# Design of SNBmodules

![SNBmodules - Class Diagram simplified V2](https://github.com/DUNE-DAQ/snbmodules/assets/31961987/1fa7cc24-bf52-4e64-ac41-356b65b51d79)


## My Design choices
* Client control and initiate transfers
* Can be modified !
* Client
  * Downloader Session
  * Uploader Session
* Bookkeeper
  * Track metadata
  * Visual interface

SNBmodules - Client Use Case diagram             |  SNBmodules - Bookkeeper Use Case diagram
:-------------------------:|:-------------------------:
![client_use_case](https://github.com/DUNE-DAQ/snbmodules/assets/31961987/3f27e6f5-e68e-4c2f-bb80-b73d5a6a4568)  |  ![bookkeeper_use_case](https://github.com/DUNE-DAQ/snbmodules/assets/31961987/04dca9c0-f687-4e49-8bc1-24117e64c898)


## Activity Diagrams
To update

# Implementation
<img width="500" align="right" alt="SNBmodules - General Communication" src="https://github.com/DUNE-DAQ/snbmodules/assets/31961987/de277347-2929-44ae-9bdd-d3775d0b211f">

* Notification system
  * Using Connectivity Service library (IOManager)
  * Use wrapper interface : interchangeability
* Transfer Interface
  * Fully modular
  * Choice of transfer protocol libraries matures to respect requirements
    * Already existing libraries : unify them in my solution
    * Fast and multi-connection support
    * SCP (for test purposes), one to one
    * LibTorrent : BitTorrent peer to peer protocol
    * RClone : HTTP protocol, one to one with multiple connections
  * Parameters parsed on transmission
* Control aspects
  * Commands
  * Graphic Interface

# Integration

## Integration tests

daqconf modifications

* snbmodules_gen.py
* snbmodulesgen.jsonnet

Implemented integration tests

* snb_1node_system_quick_test.py : one full Node (readout record 1 second ⇾ RAW ⇾ localhost transfer (with RClone SFTP) with background trigger)
* More to come : 2 Nodes file transfer
* More to come : Multi nodes and files