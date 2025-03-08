The docker process is quite simple. It consits of 3 stages or state 
* docker file
* docker image 
* docker container 

CLI--command line interface
 
### docker
* docker file--step by step for creating image 
* dependencies-- All the necessary components required to build the application
* building the image
* container
* docker hub

### advantage
* consistency across environments 
* portability
* version control environments 

### docker version 
![image](https://github.com/user-attachments/assets/4bef009c-84c8-4cd1-8a87-1b6250b125ea)
### Docker images
![image](https://github.com/user-attachments/assets/4c1dd90e-b0ce-41db-9f1e-2ce84e49070c)
### Docker pull 
![image](https://github.com/user-attachments/assets/72eac7f0-018d-4429-8606-761b09604133)
### Docker images
![image](https://github.com/user-attachments/assets/b33aa387-8476-495f-8df4-7c483b50d21f)
### `docker pull hello-world`
![image](https://github.com/user-attachments/assets/a0ee12f3-921e-4f7a-99c0-910784b52f4c)
### Remove images
* rmi---remove image 
![image](https://github.com/user-attachments/assets/8a7440d6-377f-4987-b635-997433dcfe72)

### Image run 
![image](https://github.com/user-attachments/assets/c6d236c2-cd0c-423b-8b02-4cc17964f0c6)
* a container will be created in the background when we run the `docker run hello-world`
* for viewing the container we run the below 3 command 
###  * `docker container ls`--list 
![image](https://github.com/user-attachments/assets/3c1ec9cb-dad3-4ee0-87a5-d52ad56a969c)
### * `docker ps`
![image](https://github.com/user-attachments/assets/64e7114e-0c0f-41fc-ac8d-19911c8f527a)
 ### *  `docker ps -a` ps--process
 ![image](https://github.com/user-attachments/assets/e97d1a39-f1ed-4812-ab0c-dd43046c2400)
 ### deleting the container, `docker rm<cont_id>`
![image](https://github.com/user-attachments/assets/2e1099ac-a6ac-435f-8e43-69ca0c844a8a)

### docker pull images
![image](https://github.com/user-attachments/assets/0e367da1-13e0-4068-a28d-11228b6efd9f)
### `docker image ls`
![image](https://github.com/user-attachments/assets/653e9207-bdd2-41b8-a35d-27957fcaf10c)
### docker run
![image](https://github.com/user-attachments/assets/6d4afcfc-e8a9-4ff3-99f6-ea71a733e93f)


![image](https://github.com/user-attachments/assets/c873494c-68e1-4731-937d-76d56701cfe8)
![image](https://github.com/user-attachments/assets/5b1ced84-f052-4d3f-a612-298837f0674b)
### open the browser page

![image](https://github.com/user-attachments/assets/339e0e83-aac3-4211-9021-987cde05a435)

### for changing the localhost port number
### syntax---p host_port: container_port 
### eg: 35:80
### changed port number 
* -p means port or publish 
![image](https://github.com/user-attachments/assets/4fbed7bf-17d2-4884-bf8c-5d8d26aa3fc7)

![image](https://github.com/user-attachments/assets/aa0ab58b-bcd8-4b96-b9b9-7b7863ef0cbf)

### docker login
![image](https://github.com/user-attachments/assets/152ba8b1-0749-40c7-9af2-c50fcd16b2a7)
### docker logout 
![image](https://github.com/user-attachments/assets/e97d4b4a-138f-4113-864b-3b23bb8dab89)
## flask is the web application framework 
![image](https://github.com/user-attachments/assets/1c27a08e-a138-4075-a8b3-7daaee6f8c30)
![image](https://github.com/user-attachments/assets/df228cdb-abc3-4615-bef8-bc54aea36298)
# 3RD day 
 ### * FROM- create a new build stage from a base image 
### * LABEL - add metadata to an image 
### Docker file 
![image](https://github.com/user-attachments/assets/50b15141-7b72-4233-93be-35b3eec8362f)
### docker images
![image](https://github.com/user-attachments/assets/42727386-f60e-4e4b-9d00-4400879f6f8d)
### docker login 
![image](https://github.com/user-attachments/assets/8512223a-21a6-4908-b4a6-93cbaa6f345e)
### docker push 
![image](https://github.com/user-attachments/assets/166e5ba1-7815-469c-bc74-aa2239500890)
### `docker compose up `
![image](https://github.com/user-attachments/assets/40cc6daa-53af-447c-8c5b-0ad24780d34b)
### `docker compose up -d`
![image](https://github.com/user-attachments/assets/3e756caa-c95d-4ec6-8f55-064504d1dd52)

![image](https://github.com/user-attachments/assets/ff4d77c2-8b54-453a-ad4c-a2b78213ed1a)






