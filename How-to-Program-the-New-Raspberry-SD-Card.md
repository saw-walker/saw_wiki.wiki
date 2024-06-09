# Steps

1. **Make an Image from the SD Card of the Old Raspberry Pi (Old Walker):**
   - Plug the old SD card into your personal laptop.
   - Open a terminal and run the following command to identify the name of the USB device (e.g., sda, sdb, etc.):
     ```bash
     lsblk
     ```
   - Once identified, create an image of the SD card. Ensure that `sdb` is the correct device name. The image file name, `saw_sw_backup.img`, can be modified as needed:
     ```bash
     sudo dd if=/dev/sdb of=./saw_sw_backup.img status=progress bs=4M
     ```

2. **Flash the Image File:**
   - Once the image file is ready, plug in the new SD card.
   - Use the "balenaEtcher" software to flash the image file onto the new SD card.

3. **Configure the New SD Card:**

   3.1. **Remove Unnecessary Wi-Fi Networks:**
   - Open the `wpa_supplicant.conf` file in the Raspberry Pi Terminal:
     ```bash
     sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
     ```
   - Remove the unnecessary Wi-Fi network entries and save the file.

   3.2. **Remove Unnecessary Device IP Entries:**
   - Open the `hosts` file on both the Raspberry Pi and your personal laptop:
     ```bash
     sudo nano /etc/hosts
     ```
   - Remove any unnecessary device IP entries and save the file.

   3.3. **Modify Memory Settings:**
   - Monitor system memory using the following command:
     ```bash
     htop
     ```
   - To increase the swap memory to 2048MB, open the swap file configuration:
     ```bash
     sudo nano /etc/dphys-swapfile
     ```
   - Change the `CONF_SWAPSIZE` parameter to `2048` and save the file.
   - Restart the swap service with the following commands:
     ```bash
     sudo /etc/init.d/dphys-swapfile stop
     sudo /etc/init.d/dphys-swapfile start
     ```

















