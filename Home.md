Welcome to the HBM_HEATING wiki!

To get your own version of this project up and running follow these steps:

1. Create a new, empty, Vivado project. The provided XDC file is configured for the Alveo u280 board. If you wish to use a different board you will have to configure accordingly.

2. Download the repository.

3. In vivado, click on "add or create new design sources", then click "Add Directories".

4. Navigate to the downloaded repository and select the directory named "SOURCES".

5. Add BIST.xdc as a constraint source.

6. Navigate to the IP catalog. Right click. Select "Add Repository". Select the directory "IPs" from the downloaded repository.

The project should now be ready to use.