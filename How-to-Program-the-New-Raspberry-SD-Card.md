# Steps

1. **Make an Image from the SD card of the old Raspberry PI (Old Walker):** Plug the old SD card and launch the following code in your personal laptop terminal to see the what is name of the USB, e.g., sda, sdb, etc.:
   ```bash
   lsblk
   ``` 
Then, launch the following code in your terminal to create an image of the SD card (sdb should be made sure to be true, and "saw_sw_backup" is the name of the image and can be modified.)
   ```bash
   sudo dd if=/dev/sdb of=./saw_sw_backup.img status=progress bs=0.4M
   ```

2. **Flash the Image File:**
Once the image file is ready, plug in the new SD card and use the "balenaEtcher" software to flash it on the New SD card. 

3. **Config the New SD Card:** 

3.1. Remove the unnecessary Wi-Fi Network using the following code:
```bash
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
3.2. Remove unnecessary device IP using the following code in both Raspberry PI and Personal Laptopn Terminals:
```bash
sudo nano /etc/hosts
```
3.3. Modify Memory by using the following command in Raspberry PI Terminals:
```bash
htop
```
and using the following code to increase the Swap Memory to 2024:
```bash
sudo nano /etc/dphys-swapfile
```
followed by the following command:
```bash
sudo /etc/init.d/dphys-swapfile stop
```
Then, followed by:
```bash
sudo /etc/init.d/dphys-swapfile start
```







