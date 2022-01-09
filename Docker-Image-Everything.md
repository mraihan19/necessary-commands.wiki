### Build an Image 

#### Clone the repo you want to build a docker image

##### Go to that folder run the following command

`docker build --tag bulletinboard:1.0 .`

If successful, the build process should end with a message `Successfully tagged bulletinboard:1.0.`

##### Run the following command to start a container based on your new image

`docker run --publish 8000:8080 --detach --name bb bulletinboard:1.0`

or

`docker run -d -p 4200:4200 --name bb bulletinboard:1.0`


`--publish` asks Docker to forward traffic incoming on the host’s port 8000 to the container’s port 8080.

`--detach` asks Docker to run this container in the background.

##### To access terminal inside a container 

`docker exec -it bb /bin/bash`

##### To delete a container  

`docker rm --force bb`

##### To stop 

`docker stop bb`

##### Needed to be tagged before pushing to docker hub

`docker tag bulletinboard:1.0 <Your Docker ID>/bulletinboard:1.0`

##### To push your image on to docker hub

`docker push <Your Docker ID>/bulletinboard:1.0`

#If container keeps exiting after being created

`docker run -it -p 5002:5002 --name fi2 faceimg3 /bin/bash`