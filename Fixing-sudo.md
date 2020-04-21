# Summary
* Somehow, you've lost root access, removed yourself from the sudo group, or forgot the root password.
# The fix
* Power cycle your box and wait for your GRUB2 bootloader to show up. 
* Select Advanced Options for Ubuntu
* Select your OS, but with Recovery Mode
  - If neither of these work, try to find the recovery mode menu
* Select root / Drop to root shell prompt
  - This allows you to read files only
* Remount the drive 
  - `mount -o rw,remount /` 
  - This remounts the drive with read write permissions
* Now you are root