<h1>Clonezilla live doc (Updated: 3.1.1)</h1>

<h2>Save disk image</h2>

Save 1st disk (sda) as an image on 2nd disk (sdb)

***

1. Boot the machine via Clonezilla live
1. The boot menu of Clonezilla live
1. Here we choose 800x600 mode, after pressing Enter, you will see Debian Linux booting process
1. Choose language
1. Choose keyboard layout
1. Choose "Start Clonezilla"
1. Choose "device-image" option
1. Choose "local_dev" option to assign sdb1 as the image home
1. Select sdb1 as image repository, then choose "savedisk" option
1. Input image name and select source disk
1. Clonezilla is saving disk image (sda) to the partition of 2nd disk (sdb1)

<h2>Restore disk image</h2>

Restore an image on 2nd disk (sdb) to 1st disk (sda)

***

1. Boot the machine via Clonezilla live
1. The boot menu of Clonezilla live
1. Here we choose 800x600 mode, after pressing Enter, you will see Debian Linux booting process
1. Choose language
1. Choose keyboard layout
1. Choose "Start Clonezilla"
1. Choose "device-image" option
1. Choose "local_dev" option to assign sdb1 as the image home
1. Select sdb1 as image repository, then choose "restoredisk" option
1. Select image name and destination disk
1. Clonezilla is restoring disk image on 2nd disk (sdb) to 1st disk (sda) 

<h2>Disk to disk clone</h2>

Clone small disk to larger disk

***

1.  Prepare Clonezilla live
1.  Boot your Clonezilla live via USB
1.  Choose "ToRAM" option in the boot menu
1.  Choose language
1.  Choose keyboard layout
1.  Choose "Start Clonezilla"
1.  Choose "disk_to_local_disk"
1.  Choose source disk
1.  Choose target disk
1.  Start cloning
1.  Disk is cloned 

<h2>Create Recovery Clonezilla</h2>

Create a autorun recovery Clonezilla live CD or USB flash drive

***

1. Boot the machine via Clonezilla live
1. The boot menu of Clonezilla live
1. Here we choose 800x600 mode, after pressing Enter, you will see Debian Linux booting process:
1. Choose language
1. Choose keyboard layout
1. Choose "Start Clonezilla"
1. Choose "device-image" option
1. Choose "local_dev" option to assign sdb1 as the image home
1. Select sdb1 as image repository, then choose "restoredisk" option
1. Choose the image you want to include in the recovery CD or USB flash drive:

<h2>Preseed options to do job after booting</h2>

Start Clonezilla live with sshd service on and password assigned 

***

1. The scenario
1. The options to be preseeded 

<h2>Started with sshd on and passwd assigned</h2>

Run unattended Clonezilla live via PXE or CD booting and the process can be remotely monitored 

***

1. A PXE config example for you to boot Clonezilla live via PXE, and ssh service is on, the password of account "user" is assigned

<h2>Burn Clonezilla live CD</h2>

Create Clonezilla live CD by InfraRecorder 

***

1. Create Clonezilla live CD by InfraRecorder 


<h2>LinuxLive USB creator</h2>

Create Clonezilla live USB flash drive by LinuxLive USB creator 

***

1. Create Clonezilla live USB flash drive by LinuxLive USB creator

<h2>lite server</h2>

Run a Clonezilla lite server to do massive deployment from an image via multicast mechanism 

***

1. Boot the machine via Clonezilla live
1. The boot menu of Clonezilla live
1. Here we choose 800x600 mode, after pressing Enter, you will see Debian Linux booting process
1. Choose language
1. Choose keyboard layout
1. Choose "Start Clonezilla"
1. Choose "lite-server" option
1. Now we have to mount the image repository.
1. Select sdb1 as image repository, then choose "restoredisk" option
1. Select image name and destination disk 