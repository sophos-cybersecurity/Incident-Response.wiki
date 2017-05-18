Below is the method we setup our incident response tool removable device.

Its recommended to use a hardware encrypted USB to use as the IR Tools removable device which is attached to the target system. This is to ensure the security of the information gathered from the target system.

For the purposes of our scripts we name the device IR_Tools (this can be changed to whatever you desire and will need to be reflected in the variables of the scripts). Below is the structure of the device. We simply maintain a zip of these folders and it is extracted to the root of the removable device:

* IR_Tools
   * evidence
      * DIRTY
      * memory-captures
   * scripts
   * logs
   * tools
      * windows
      * linux
      * osx

evidence - We use this folder to output the results from the 

Ensure that the device is formatted accordingly:
* Windows - ExFAT (Allows files greater than 4GB to be written to the drive)
* Mac OSX - HFS+
* Linux - Ext4/ExFAT