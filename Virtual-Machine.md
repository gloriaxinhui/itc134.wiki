# Set up your virtual machine!
Step 1: Download your VMware software [here](http://seattlecentralitprograms.com/resources/discount-software/)

Step 2: While downloading, Copy the Android Operating System from the USB drive (handed around in class) into my thumb drive.

Step 3: Launch VMWare Workstation Pro

Step 4: Select open a virtual machine

Step 5: Select RC1 folder from my thumb drive. open the file called Android-x86 5.1 RC1.vmx

Step 6: set memory to 4GB

Step 7: Press play to turn on the virtual machine. Choose "I copied it".


***

## Play around inside of the virtual machine:

### 1. Terminal Emulator
* Gives you access to absolutely everything within the OS.

* This is Linux and can use all Linux commands

 * Type top to display all currently running processes. The number on the right is the PID, or Process ID.

 * kthreadd is the kernel itself. (Usually anything with k in front of it is the kernel. DO NOT kill anything with k in front of it...unless you are trying to break things.)

 * Press Ctrl+C (standard “break command”) to stop monitoring currently running processes.

* Type ls (l as in llama and s as in salamander) to display directories (stands for List Shit or List Stuff)

 * Typing ls -l will show you the directories with file type information and permissions information

* Type cd /etc to change to the /etc directory

 * Note: type history to see what commands you have used during the terminal session

* Type exit to close out of the Terminal Emulator

* Type whoami to find out your username

* Type su for superuser access (aka gaining root access or becoming root)

 * This produces a popup making sure you know what you’re doing

 * Type exit to revert back to normal user

 * Type exit again to log out of the terminal
### 2. DevTools

* Tools for testing apps that you are developing
* In Developer Options, you can enable things such as Show CPU Usage (displays CPU stats in the upper right corner), Show touches (for visual feedback on the touchscreen bitmap), and Process Stats (described as “Geeky stats about running processes”).

[Source/credit](https://github.com/craigbpeterson/ITC134/wiki/Documentation-for-Launching-the-Android-Virtual-Machine-with-VMWare)
