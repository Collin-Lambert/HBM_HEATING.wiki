## Creating the Project

1. Create a new, empty, Vivado project. The provided XDC file is configured for the Alveo u280 board. If you wish to use a different board you will have to configure accordingly.

2. Download the repository.

3. In vivado, click on "add or create new design sources", then click "Add Directories".

4. Navigate to the downloaded repository and select the directory named "SOURCES".

5. Add BIST.xdc as a constraint source.

6. Navigate to the IP catalog. Right click. Select "Add Repository". Select the directory "IPs" from the downloaded repository.

7. Generate bitstream and program the board.

8. Open the Vivado hardware manager and add all the activity channels for both HBMs. This will allow you to see the total throughput.

This should be all you need to successfully get this project up and running


## Opening the HBM terminal
1. Open the "HBM_TERM" folder and open main.cpp

2. On the first line of the main function change the serial port to the correct one for your device.

3. Navigate to the HBM_TERM folder. Type the following...
- mkdir build
- cd build
- cmake ..
- make

4. Run the generated executable.

alternatively, run the program from your IDE.

## Terminal Commands

When either "help" or an invalid command is entered the following is shown:

         help               - displays this list
         start              - enables reading / writing test
         stop               - halts reading / writing test

         write_set          - sets port mode to write
         read_set           - sets port mode to read
         queued_read_set    - enables queued reading
         queued_write_set   - enables queued writing

         write / read / queued_write / queued_read support the following options:
                 -ports [port_select]                    - 32 bit hex number for which ports to enable
                 -mode [addressing_mode (inc or static)] - specifies whether to increment address or not
                 -length [transaction_length]            - 4 bit hex number for length of transaction

         address_inc_set        - enables address incrementing
         address_static_set     - disables address incrementing
         reset_uart             - resets the uart
         port_select            - 32 bit hex number for which ports to enable
         transaction_length_set - 4 bit hex number for length of transaction
         exit                   - to exit


More in depth descriptions for certain commands are as follows:

read_set. 


