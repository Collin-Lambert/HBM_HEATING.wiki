# Base Read / Write FSMs
**Please note that these state machines are generalized versions of their actual implementations**

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/READFSM.png)  
The above FSM handles both requesting reads and doing the function of reading. This means that the FSM must wait for a read to complete before requesting another read. This leads to large amounts of down time. This FSM comes directly from [here](https://github.com/Capstone2022Team17/drgbl)

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/WRITEFSM.png)  
The above FSM handles both requesting writes and doing the function of writing. This means that the FSM must wait for a write to complete before requesting another write. This leads to large amounts of down time. This FSM comes directly from [here](https://github.com/Capstone2022Team17/drgbl)

# Queued Read / Write FSMs
**Please note that these state machines are generalized versions of their actual implementations**\
\
To successfully saturate the HBM chips, reads and writes must be queued. This is only possible if the issuence of read/write requests is effectively independent of the execution of reads/writes. This is done by separating the handling of request issuance and transaction execution into their own separate state machines.

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/QREADFSM.png)  
The above FSMs handle read issuance and read execution respectively. These two state machines work independently of each other until the read queue is saturated at which point no more requests will be issued.

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/QWRITEFSM.png)  
The above FSMs handle write issuance and write execution respectively. These two state machines work independently of each other until the write queue is saturated at which point no more requests will be issued.