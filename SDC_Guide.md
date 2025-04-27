
## Using the VCC SDC simulator DLL

 The Vcc SDC Dll is an attempt to simulate Darren Atkinson's SDC floppy drive emulator.  It is not an emulator of Darren's emulator.  It is a simulation that mimics some of, but not all of, the features of that emulator.  The simulator is reverse engineered from information found in the CoCoSDC_UserGuide and other sources as well as from tests of software designed to work with the SDC.

I do not own a SDC to test with so it is likely sdc.dll emulation will not exactly match SDC functionality.  Also many features have intentionally been left out.  Typical of these are the SDC functions used to create and manage sdcard files.  These are needed on a real Coco3 but are easier to do using the Windows operating system that Vcc runs on.

## Floppy ports and port isolation

The SDC uses the floppy ports to communicate with software such as SDC-DOS.  The same ports are used to communicate with the floppy controller.  If both the SDC and a floppy interface are installed in a Multi Pak Interface the SCS pack select signal must be used to choose which controller sees the floppy ports.  SDC software relies on cart select to isolate the ports from the floppy controller.  

An enhancement to Vcc's mpi.dll was required to selectively control port isolation.  For proper SDC operation the MPI should be configued to have FD502.dll should be in mpi slot 4 and SDC.dll should be in mpi slot 3.  Slot 3 should be selected and Disable Cart Select should not be checked.

## Virtual Disk Images

The VCC SDC emulator supports JVC and VDK images.  It does not support SDF images, or any images that do not contain sector data in a single contiuous array.  This excludes formats that contain per sector check sums or track specific information that might be found on real hardware.  SDC.dll expects image files to contain an array of 256 or 512 byte sectors preceeded by an optional header of less than 256 bytes.  

The contents of the header could be examined by the SDC dll to determine more advanced information about an image organization but currently the only header information being used is the number of sides on the virtual disk.  Because the number of sectors per track is fixed the only extra information needed to locate a specific disk track is the number of sides.  In practice almost all of the available media for the virtual environment is usable by the simulator.

## Becker Interface

For performance reasons most emulators, including VCC, use a pair of unused floppy ports (the Becker interface) to communicate with a drivewire server via a TCPIP socket connection.  Because VCC uses a seperate MPI slot for becker.dll these ports can not be isolated like the other floppy ports.  The Multi Pak Interface modifications to allow this ports even with the SCS signal enabled.  This means the simulator will not work properly with earlier versions of the MPI.dll.

Stock SDC-DOS is designed to work with a real CoCo and it uses the coco bitbanger to connect to a drivewire server.  This means it can not interface to drivewire on Vcc.  A custom SDC-DOS could be modified to use the becker interface.  This work is best done by those with experiance in such modification.

## Flash Banks

SDC.dll maintains a list of rom files that can be loaded using sdc flash control command.  The content of a rom file is loaded into sdc cart rom when selected.  In rom mode VCC maps the selected cart's rom to address 0xC000.  The roms can be accessed using the SDC-DOS 'RUN@n' command.

## Joystick
SDC-DOS assumes a self centering joystick is being used.  This means that "mouse" is not a good option for joystick emulation.  It might be better to use "keyboard" or avoid using joystick mode if you do not have a WASD or self centering controller.


## Cloud9 clock

SDC.dll contains a Cloud9 RTC clock emulation.  Software that can access this clock can use it to get the date and time.

## Configuration menu
                                   
<p align=center><img src="images/sdc1.png" alt="sdc1."></img></p>

The SDC Config menu is reached by selecing Cartridge/SDC Config.


*SD Card Path*:  At the top you can enter the SD card path.  This can be any Windows directory that you have write access to or it could be an actual SD card mounted on windows.  If you double click on the edit box a dialog comes up that allows you to select the directory.


*Flash Banks*:  Next there is a list of the rom files that represent the SDC flash bank.  Double clicking on one brings up a dialog that lets you select the rom.  It is reccomended that sdc-dos be in bank 0.


*Enable Clock*:  Following that is a check box that enables a Cloud9 clock.  This can be used by Nitros9 if the correct driver is included in the OS9boot file.  Harddisk.dll also contains a Cloud9 clock.  If it is installed in the MPI with SDC.dll you should disable one of the clocks to avoid conflicts.


*Next Disk*:  The "Next Disk" button on the bottom of the config dialog mounts the next disk in a set to drive 0.  This differs from the real SDC somewhat.  If a disk is mounted using a wildcard or a partial match on the name Vcc's SDC simulator will get a list of matching disk images and will mount each is succession as "Next Disk" is pressed.  

The current version of the simulator does not sort the files, they are presented in the order on disk.


The "OK" button saves the settings to the Vcc ini file and exits the config dialog.
