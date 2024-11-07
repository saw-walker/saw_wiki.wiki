# Docker NGINX 

# Simple Hello, World!

1. **Create a simple HTML file:** 
Create a directory for the project: and an index.html file inside it:

   ```bash
   mkdir ~/nginx-hello-world
   cd ~/nginx-hello-world
   ```
Add an index.html file inside it without image:
   ```bash
   echo '<!DOCTYPE html><html><head><title>Hello World</title></head><body><h1>Hello, World!</h1><p>Hi Docker / NGINX ....</p></body></html>' > index.html
   ```

OR with image:

   ```bash
   echo '<!DOCTYPE html><html><head><title>Hello World</title></head><body><h1>Hello, World!</h1><p>Hi Docker....</p><img src="image.jpg" alt="Sample Image"></body></html>' > index.html

   ```

`image.jpg` is already saved in the directory of `~/nginx-hello-world`

2. **Create a Dockerfile::** 
Create a Dockerfile in the same directory:

   ```bash
   nano Dockerfile
   ```
Then, Add the following lines to the `Dockerfile`:

   ```bash
   FROM nginx:latest
   COPY index.html /usr/share/nginx/html/index.html
   ```

If there is an image:

   ```bash
   FROM nginx:latest
   COPY index.html /usr/share/nginx/html/index.html
   COPY image.jpg /usr/share/nginx/html/image.jpg
   ```


3. **Build the Docker image:** 
Run this command in the terminal to build the Docker image:

   ```bash
   sudo docker build -t nginx-hello-world .
   ```

4. **Run the Docker container:** 
Start the container using:

   ```bash
   sudo docker run -d -p 8080:80 --name hello-world-container nginx-hello-world
   ```
If you want to change the link, only change `8080` to your favorite number such as `8081`.

5. **Access the web server:** 
Visit `http://localhost:8080` in your web browser to see the "Hello, World!" message.

6. **Check the Containers' Status:** 

   ```bash
   sudo docker status
   ```
Then, remove the containers you want, where `XX` is the first two numbers of the container ID: 

   ```bash
   sudo docker rm -f XX
   ```

