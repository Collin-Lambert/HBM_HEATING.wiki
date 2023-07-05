## Creating the Project

1. Create a new, empty, Vivado project. The provided XDC file is configured for the Alveo u280 board. If you wish to use a different board you will have to configure accordingly.

2. Download the repository.

3. In vivado, click on "add or create new design sources", then click "Add Directories".

4. Navigate to the downloaded repository and select the directory named "SOURCES".

5. Add BIST.xdc as a constraint source.

6. Navigate to the IP catalog. Right click. Select "Add Repository". Select the directory "IPs" from the downloaded repository.

7. Right click the block diagram and click generate output products.

8. Generate bitstream and program the board.

9. Open the Vivado hardware manager and add all the activity channels for both HBMs. This will allow you to see the total throughput.

This should be all you need to successfully get this project up and running


## Opening the HBM Terminal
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

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/help.png)

The following are usage examples that apply to read_set, write_set, queued_read_set, and queued_write_set.

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/basic_read_set.png)

![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/read_set.png)

note: the order of the options doesn't matter


