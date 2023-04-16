First of all we have to create the following files in the root folder.

Dockerfile

```bash
### STAGE 1: Build ###
FROM node:18.10-alpine AS build
WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
RUN npm run build

### STAGE 2: Run ###
FROM nginx:1.17.1-alpine
COPY nginx.conf /etc/nginx/nginx.conf
COPY /dist/my-first-docker-image /usr/share/nginx/html
```
we have to change the name of the folder with our project's folder name.

.dockerignore

```bash
node_modules
```
we can ignore other files to improve the compilation and the size of our image.

nginx.conf

```bash
events{}
http {
    include /etc/nginx/mime.types;
    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;
        location / {
            try_files $uri $uri/ /index.html;
        }
    }
}
```
With all this files configured, we have to build our app with production configuration.

```bash
ng build --configuration production
```
Then we have to execute different docker commands to create the image and to push it to dockerHub.

```bash
docker build -t mf-docker-image .
```
we can see if the image was successfully created with 
```bash
docker image ls
```
then we can run the app and create a container but is not necessary
```bash
docker run --name mf-docker-container -d -p 8080:80 mf-docker-image
```
To upload or push the image to dockerHub we have to run the following command
```bash
docker push aitorlanch8/mf-docker-image
```