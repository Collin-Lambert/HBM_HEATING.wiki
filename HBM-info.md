The following is what I found important for this project. More in depth info can be found [here](https://docs.xilinx.com/r/en-US/pg276-axi-hbm/Introduction)

## Basic Info
High Bandwidth Memory (HBM) has an operating range of 0-45 degreese celcius. If these chips are to be used in a hard environment, such as on a spacecraft, the must somehow be heated.  

This project aims to create hardware designs that can heat up HBM chips without any external heaters.  

To accomplish this, this project was built using the Xilinx Alveo u280 board. This board contains a Xilinx ultrascale+ FPGA and two HBM chips. Each HBM chip has a capacity of four gigabytes for a total of eight gigabytes. To interact with these chips Xilinx provides the [AXI HBM Controller IP](https://docs.xilinx.com/r/en-US/pg276-axi-hbm)  

The theoretical maximum data rate for the HBM chips is 460 GB/s. Due to the need to perform memory refresh operations, however, the actual maximum throughput is about 7% lower than the maximum. This gives a data rate of about 427 GB/s.

## HBM addressing

The high bandwidth memory chips combine to form four bank groups which each contain four banks. This leads to a total of 16 banks which correspond to 4 bits of addressing.  

Within each bank there are 14 bits of row addressing and 6 bits of column addressing. Only one row can be activated at any given time. All designs should take this fact into consideration if transaction speed is important. There are 33 total bits of addressing.  

The address map that I've chosen to use is a row, bank, column configuration. It's specifics are as follows

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/Addressing.png)  
credit Xilinx

The HBM address bits are further broken down into the following:
* bits 27-14 address the rows
* bit  13 is the first bank group addressing bit
* bits 12-11 address the bank within the bank group
* bits 10-6 address the columns
* bit  5 is the second bank group addressing bit

The bank group bits are split as to maximize transaction efficiency. This is due to how the DRAM chips function.  

bits 4-0 must be left untouched by the user. those 5 bits correspond to 32 addresses which are used by the HBM controller. If the user tries to use these bits it will lead to an unaligned axi transaction which greatly reduces the throughput of the HBM.

The HBM controller allows for each axi port to access any memory address. Using this feature, however, leads to a loss in throughput. As such I've chosen to only let each axi port access their native address range.

Lastly, the following formula is used to calculate the next transaction address.\
\
**ADDRESS_NEXT = ADDRESS_PREV + num_bytes_per_transfer * num_transfers**

## HBM queuing
The above addressing option was chosen because it enables the built in 64-deep queue in the HBM controller. This addressing option also allows for reordering to be enabled which helps to increase efficiency.  

The basic read and write modes (write to an address, wait for response, write to another address) do not utilize transaction queuing. This greatly reduces efficiency. Interestingly, to fully saturate the HBM there must be about 12 queued transactions per axi port. As such, the queued read and write modes queue 60 transactions (an arbitrary amount that I chose) before going through with any writes or reads.

## AXI info
The HBM controller has a fixed axi size of 32 bytes per transfer. (this explains the bottom five unused bits of addressing). The HBM controller does, however, have variable axi length. I've chose to use the maximum allowed which is 16 transfers. Finally, the HBM controller only supports transcation types of INCR or WRAP. I've chosen to use INCR.
