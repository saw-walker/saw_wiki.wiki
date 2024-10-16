# Access To the Interface in the First Walker (Training_18)

Type the IP address 192.168.4.10 into the browser to access the interface page on your machine. 

# Docker

1. **Access Docker:** 
Navigate to the Docker directory on your Raspberry Pi by typing the following command:

   ```bash
   cd docker
   ```
 
2. **Monitor Docker Containers:** 
Check the running Docker containers by using this command:

   ```bash
   sudo docker container ls
   ```

   Then navigate to the following:

   ```bash
   cd saw_sw
   ```

   Then launch the following code:

   ```bash
   cat docker-compose.yml
   ```

   Then launch the following code to update the inerface:

   ```bash
   sudo docker compose pull
   ```

   Then run the interface:

   ```bash
   sudo docker compose up -d
   ```
