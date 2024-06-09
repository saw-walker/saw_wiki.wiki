# Steps

1. **Make an Image from the SD card of the old Raspberry PI (Old Walker)**: launch the following code in your personal laptop terminal:
   ```bash
   sudo dd if=/dev/sdb of=./saw_sw_backup.img status=progress bs=0.4M
   ```
