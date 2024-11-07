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

3. **Navigate to `saw_sw` Directory:** 

   ```bash
   cd saw_sw
   ```

4. **View Docker Compose File:** 
You can view the contents of the docker-compose.yml file by running:

   ```bash
   cat docker-compose.yml
   ```

5. **Update the Interface:** 
To update the interface, pull the latest changes from Docker by running:

   ```bash
   sudo docker compose pull
   ```

6. **Run the Interface:** 
Start the interface in detached mode with:

   ```bash
   sudo docker compose up -d
   ```

7. **NGINX:**  (`https://youtu.be/bi3D7F8owJI`) 
Start the NGINX container with: 


   ```bash
   sudo docker container run -p 80:80 nginx
   ```
Then, run the browser and check the address: `localhost`

If you want to have another container with NGINX:
   ```bash
   sudo docker container run -name Mohammad-nginx -d -p 81:80 nginx
   ```
Then, run the browser and check the address:`localhost:81`



