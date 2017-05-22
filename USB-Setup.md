This is the recommended method to setup the incident response tool removable device.

We recommended to use a hardware encrypted USB, for the IR Tools removable device to attach to the target system. This is to ensure the security of the information gathered from the target system.

The scripts expect the device volume to be named 'IR_Tools' (this can be changed to whatever you desire, however, you will need to reflect this in the variables within the scripts). 

This is the structure used and is maintained in a zip, then extracted to the root of the removable device:

* IR_Tools
   * evidence
      * memory-captures
   * scripts
   * logs
   * tools
      * windows
      * linux
      * osx

Folder Use:
* evidence - This folder to output the results from the scripts that are run
* scripts - Contains the scripts to gather information from the target system
* logs - Logs generated from the scripts being run
* tools - These folders contain the tools required by the scripts

Obtain the open source pmem acquisition suite from [Rekall](http://www.rekall-forensic.com/docs/Tools/). This will need to be present on the removable for the script to function correctly. If you change the location of the tool please update the variable in the script to its correct location.

Ensure that the device is formatted accordingly:
* Windows - ExFAT (Allows files greater than 4GB to be written to the drive)
* Mac OSX - HFS+
* Linux - Ext4/ExFAT