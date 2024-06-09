# Steps

1. **Make an Image from the SD card of the old Raspberry PI (Old Walker):** Plug the old SD card and launch the following code in your personal laptop terminal to see the what is name of the USB, e.g., sda, sdb, etc.:
   ```bash
   lsblk
   ``` 
Then, launch the following code in your terminal to create an image of the SD card (sdb should be made sure to be true, and "saw_sw_backup" is the name of the image and can be modified.)

   ```bash
   sudo dd if=/dev/sdb of=./saw_sw_backup.img status=progress bs=0.4M
   ```

2. ** Flash the Image File:**

