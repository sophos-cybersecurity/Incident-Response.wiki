Below is the method we setup our incident response tool removable device.

Its recommended to use a hardware encrypted USB to use as the IR Tools removable device which is attached to the target system. This is to ensure the security of the information gathered from the target system.

For the purposes of the scripts name the device 'IR_Tools' (this can be changed to whatever you desire, however, you will need to reflect this in the variables of the scripts). Below is the structure used and is maintained in a zip and extracted to the root of the removable device:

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

Ensure that the device is formatted accordingly:
* Windows - ExFAT (Allows files greater than 4GB to be written to the drive)
* Mac OSX - HFS+
* Linux - Ext4/ExFAT