# Config A New Ubuntu

Initially, install the Ubuntu according to the instructions. Then follow the following steps.

# Steps

1. **ssh pi:** Launch the following command in your personal laptop terminal:

   ```bash
   sudo nano .ssh/config
   ```
Then, type the following code in the opened window:
   ```bash
Host pi
   Hostname 192.168.4.2
   Port 22
   User pi

Host github.com
  Hostname ssh.github.com
  Port 443
  User git
   ```

2. **Github**: Go to github >>-- login >>-- setting >>-- SSH and GPG Keys >>-- New SSH Key:
Title: SSH Key Personal Laptop
Key:

3. **Key**: search on google: `Generating a new SSH Key and adding it to the ssh-agent`, Then copy the following:

   ```bash
   ssh-keygen -t ed25519 -C "sarajchi@gmail.com"
   ```
Then, type it in a your laptop terminal and press enter.

Then, in response type: 

   ```bash
/home/Mohammad/.ssh/id_personal
   ```

Then, type:

   ```bash
cat .ssh/id_personal
   ```

