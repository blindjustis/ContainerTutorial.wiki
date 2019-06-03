## Building  a Docker Image

* Open powershell in the directory the repo was cloned into
* Make sure to switch to the git branch `docker`

### Changes
There are two changes in this branch.

The first adds the file `dockerfile` with the docker build commands to the solution and to the projects that will create containers. It also adds a `.dockerignore` file, that stops copies from the local filesystem from copying un-neccessary files.

The second changes the configuration files for the projects.
**You will need to edit these to use them on your own machine**
Open the `appsettings.json` file in each of the following projects {Incdev.IS, Incdev.API, MVCClient} and replace the text `YOURMACHINE` with your machine name and domain.

### Build and publish the code
The deployment primative for kubernetes is the container image. The most popular container system for creating these images is Docker.

**You will need docker desktop installed.**

To build a docker image you nedd only create a `dockerfile` that contains the commands to construct the image.
The build is then kicked off by running the comandline utility `docker build ... params as required ...`

For this application there is a project that is a dependency of the projects that will be built into images.

So the build for this application is in two stages.
The first uses the .Net core SDK image and compiles & publishes the source code.
The second copies the build output to images based on the .Net core Runtime image,
one for each image that will be deployed.

* From the directory with the `.sln` file, run the following command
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

* discuss the --rm and the difference between a container and an image

Exit the bash shell

### build an image suitable for deployment

* run the following command (note that the repo name must be in lower case!)

``` 
docker build -t incdev.is:1.0 -f .\Incdev.IS\dockerfile .
```

The docker file is:
 
```
FROM incdev:latest AS publish
WORKDIR /src/Incdev.API/out

FROM microsoft/dotnet:2.2-aspnetcore-runtime
WORKDIR /app
EXPOSE 80
COPY --from=publish /src/Incdev.API/out /app
ENTRYPOINT ["dotnet", "Incdev.API.dll"]
```
Note that this says that the image will "expose" port 80, see later for an explanation.

```
docker images 
```

* see the image incdev.is:1.0
* we cant run bash to explore this one - it's not installed in the much smaller runtime container.

But we can run the container:

```
docker run --rm -p 5000:80 incdev.is:1.0
```

You can browse to the home page of the identity server at localhost:5000
This run is connected to the terminal so you can shut it down with ctrl-c.

this runs the default app in the dockerfile, and maps the website port in the running container (80) to port 5000 on the host machine.

If you get some rubbish about the port being unavailable - it's either the port chosen on the host is in use or you need to restart docker 

¯\\_(ツ)_/¯ This last case can usually be avoided by shutting down docker before shutting down your machine.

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
* hopefully you can see this this would get a bit horrible with lots of instances of containers...

### Lets unpick those docker run commands.
The runtime images were created with Port 80 exposed.

The docker runtime creates an internal network for its containers.
When a container is started the access to the host's network can be controlled by two command line switches.

#### -p Port Mapping
The first flag is `-p portOnHost:portOnContainer`. 
For example in the first command `-p 5000:80`
It means that the port 80 on the docker environment network ip for this container will be mapped to port 5000 on localhost.

In the second command, no port is mapped with `-p`. It only exposes port 80 on the internal docker network.
It also uses the `--name serverName` flag. In this case `--name api`. 
That sets the name of the instance to `api` and other containers can ask to be told the docker network ipaddress of the server `api` on startup.

The Third command want to be able to call the `api` server. It gets the address for `api` configured on startup with the `--link name:name` flag. In this case we dont alias the instance name and leave it as `api` so the flag is `--link api:api`. This means that an order has now been imposed on the start-up: `api` must be running before the mvc container starts.

These environments use the following configuration:

```json
{
  "Endpoints": {
    "IS": "http://mymachine.domain.com:5000",
    "API": "http://api",
    "APP": "http://localhost:5002"
  },
  ...
}
```

So the API is connected to as `http://api`

Also note that the identity server has the address `http://mymachine.domain.com:5000`. Not `http://localhost:5000` that is used in the original application.

This is because the default level of docker networking configures each running container as if wit we a different machine, i.e. localhost only connects to the container. So the MVC Client could not check the tokens with the Identity Server by connecting on localhost. The configuration for the client is still localhost, but on the 5002 port. This value will only be used in the redirect from the Identity Server on login, and goes to the web browser which will reconnect to the MVC Client on the host's localhost on port 5002.


### Network Integration
There is another flag that can be used when a container is started. 

Flag

`--net none` this configures the running container so that is has no access to either the docker network or the host networknetwork. It can still write to files on a volume share though. Also see `--net containerName` below.

`--net bridge` this configures the container so that it accesses the internal Docker network. This is the most common secure configuration and is the default if there is no `--net flag`. The localhost interface connects only to it's self. In this configuration, a port mapping is required to bridge the container to the host network e.g. `-p 5000:80`

`--net containerName` this is a configuration referred to a a joined network. In this case the container started with this flag has full network access to the container called containerName. In this configuration even 127.0.0.1 is shared. That container could have been started with `--net none`. An example may be an app that uses MongoDB in it's default configuration. The default configuration for MongoDB is connect on  127.0.0.1 and no authentication. If the MongoDB instance was started with `--net none` and the name `mongo`, the app container could access the MongoDB container by starting with `--net mongo`. If someone else can start a docker container, there is no security, but otherwise, there is no way an outside actor or a rogue container (where the code in the container is attempting a connection) can connect to the database.

`--net host` In this configuration, the container is connected directly to the host network. No port mappings are required. It is generally considered insecure.