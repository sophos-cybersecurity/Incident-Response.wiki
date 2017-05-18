Below is an overview of the scripts created and how to use them:

## Memory Acquisition

Memory Acquisition from physical system using the open source pmem acquisition suite from [Rekall](http://www.rekall-forensic.com/docs/Tools/). This will need to be present on the removable for the script to function correctly.

### mac_pmem_capture.sh:
1. Plug the USB into the target machine and open Terminal
2. Change directory to the location of the script:
`cd /Volumes/IR_Tools/scripts`
3. Run the following command to capture the memory from the machine:
`sudo ./mac_pmem_capture.sh`

Logging information for the scripts will be created under the log directory on the USB.

The script will capture the memory and then perform an MD5 and SHA1 calculation on the resulting aff4 file under the evidence/memory_captures folder. A new folder will be created under this location using the hostname of the machine. The script will also gather basic machine information.

### lin_pmem_capture.sh
1. Plug the USB into the target machine and open Terminal
2. Change directory to the location of the script:
`cd /media/<user>/IR_Tools/scripts`
3. Run the following command to capture the memory from the machine:
`sudo ./lin_pmem_capture.sh`

Logging information for the scripts will be created under the log directory on the USB.

The script will capture the memory and then perform an MD5 and SHA1 calculation on the resulting aff4 file under the evidence/memory_captures folder. A new folder will be created under this location using the hostname of the machine. The script will also gather basic machine information.