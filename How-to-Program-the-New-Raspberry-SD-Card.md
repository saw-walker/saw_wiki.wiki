# Steps

1. **Make an Image from the SD card of the old Raspberry PI (Old Walker)**: launch the following code in your personal laptop terminal to see the what is the name of USB, e.g. sda, sdb, etc.:
   ```bash
   lsblk
   ``` 
Then, launch the following code in your terminal to make an image of the SD card (sdb should be make sure is true and "saw_sw_backup" si the name of image and can be modified.)

   ```bash
   sudo dd if=/dev/sdb of=./saw_sw_backup.img status=progress bs=0.4M
   ```
