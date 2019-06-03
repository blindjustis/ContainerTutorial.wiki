# Building  a Docker Image

* Open powershell in the directory the repo was cloned into
* Make sure to switch to the git branch `docker`

### build and publish the code

* run the following command
```
docker build -t incdev:latest -f dockerfile .
```

**NOTE** dont miss the last 'dot' it sets the directory the build starts from on the local machine. 
It will pick up the `.dockerignore` and `dockerfile` file from here, and it will be the base directory for any copies from the local filesystem in the dockerfile.

This command will: 
1) download the sdk2.2 image, 
1) copy the local code into the image
1) start the image as a container running the command  `dotnet publish -c Release -o out`

* This file (the dockerfile) is what is executed to make the build,

```
#Build whole solution
FROM microsoft/dotnet:2.2-sdk as build-env
WORKDIR /src
COPY . ./
RUN dotnet publish -c Release -o out | tee log.txt
```

* run the command

```
docker images
```

*see incdev:latest in the list


* run the image as a container - but running bash as the executing process

```
docker run --rm -ti incdev:latest bash
```

note that the default login dir is the workdir - /src and it contains the source
check `ls Incdev.IS/out` it contains the published files

* discuss the --rm and teh difference between a container and an image

Exit the bash shell

### build an image suitable for deployment

* run the following command (note that the repo name must be in lower case!)

``` 
docker build -t incdev.is:1.0 -f .\Incdev.IS\dockerfile .
```

* view the dockerfile
* run the command 

```
docker images 
```

* see the image incdev.is:1.0
* we cant run bash to explore this one - it's not installed in the much smaller runtime container.

But we can run the container:

```
docker run --rm -p 5000:80 incdev.is:1.0
```

this runs the default app in the dockerfile, and maps the website port in the running container (80) to port 5000 on the host machine.
(If you get some rubbish about the port - it's either the port chosen on the host is in use or you need to restart docker ¯\_(ツ)_/¯

* We can build the other containers

```
docker build -t incdev.api:1.0 -f .\Incdev.API\dockerfile .
docker build -t mvcclient:1.0 -f .\MVCClient\dockerfile .
```

* And run them all - this time in the background

```
docker run --rm -d -p 5000:80  incdev.is:1.0
docker run --rm -d --name api incdev.api:1.0 
docker run --rm -d -e ASPNETCORE_ENVIRONMENT=development --link api:api -p 5002:80 mvcclient:1.0
```

* run docker ps - see the running containers
* try localhost:5002 - it still works
* note the difference between the identity server link (hostname not localhost) and the link to the API service
* hopefully you can see this this would get a bit horrible with lots of instances of containers...