---
up: []
related: []
created: 2026-11-29
---


container - application
docker - 
Why we need docker?
- node v-22 --> docker(v-22) -> v25

#### Virtual Machine?
- CPU -> RAM-> Storage-> 

#### Hypervisor



#### How to run ngnix
```docker
docker run --name my-ngnix -p 8000:80 ngnix
```

#### Docker File
```ts
FROM node:20-alpine // alpine is node 20 distribution, it has node 20 installed

WORKDIR /app //app folder inside the docker

ENV NODE_ENV=production //it is produuction, devDepen will not install

COPY package*.json // copy all package.json file

RUN npm ci --only=production

COPY ..

EXPOSE 5000

CMD ["node", "index.ts"]
```

#### Create docker images

`docker build -t my-image .  //-t means tag`

#### Check Docker Images
`docker images`

#### Create Container
```ts
docker run --name my-container -p 5000:5000 my-image:latest
```


Docker file read-only

#### How to check docker container
`docker ps`
`docker ps -a ` 

#### Remove docker container
```ts
docker rm 4eef
```

#### Stop Docker Container
```ts
docker container stop 4eef
```


#### Docker Image Commands
| Command            | Example                     | What it does                   |
| ------------------ | --------------------------- | ------------------------------ |
| docker pull        | docker pull ngnix           | Download image from Docker Hub |
| docker images      | docker images               | List all local images          |
| docker build       | docker build -t my-app .    | Build image from DockerFile    |
| docker rmi         | docker rmi ngnix            | Remove an image                |
| docker tag         | docker tag my-app my-app:v1 | Add tag/version to image       |
| docker push        | docker push username/my-app | Push image to registry         |
| docker image prune | docker image prune          | Remove unused images           |
| docker inspect     | docker inspect ngnix        | View image details             |



