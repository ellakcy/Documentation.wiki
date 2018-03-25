# What is docker

Docker is the technology that allows you to isolate the execution of applications into separate, portable and scalable execution environments having minimum affect on the main system. You can consider them as lightweight virtual machines.

Please keep in mind that:
* *image*: Is the "recipe" for a docker container. Similar to a Virtual Machine image but different.
* *container*: Is your image being active and running.

For more about the difference between the differences of image and container please have a look on: http://stackoverflow.com/questions/23735149/docker-image-vs-container

# How can I install it to my system?

Please have a look on: https://docs.docker.com/engine/installation/

For development, testing and playing around I thing the CE edition of docker is your bull's eye option: https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/

# What is the Difference between Docker image and a full Virtual Machine?

Please have a look on: http://stackoverflow.com/questions/16047306/how-is-docker-different-from-a-normal-virtual-machine?rq=1

# How a Docker image is created:

All images are described by a specific file, named *Dockerfile*, and it has a specific syntax. For the syntax please have a look at: https://docs.docker.com/engine/reference/builder/ .
For authoring Dockerfiles [Atom](http://atom.io) editor with [language-docker](https://atom.io/packages/language-docker) plugin is recomended. Also you can use VS Code that has docker support too.

After authoring the Dockerfile you can build it by running the following commands (on a GNU/Linux or similar environment):
```
cd ^Project path^
docker build --no-cache .
```

Please keep in mind that on Dockerfile the Last entry must be a `RUN` one, and  with that the container runs the desired software on the **foreground** so please is strongly advised **NOT** to run services inside your container.
eg. for apache in the end of a Docker file MUST have:

```
RUN /usr/sbin/apache2ctl -D FOREGROUND
```
If the las `RUN` command is terminated then the whole container gets terminated, regardless the way that gets terminated.

# `CMD`, `ENTRYPOINT` and `RUN` Differences:

Please have a look on the following:
* http://stackoverflow.com/questions/35452760/difference-between-cmd-and-entrypoint-in-dockefile
* https://til.codes/docker-run-vs-cmd-vs-entrypoint/

# How to run a docker image

After the successful build of the docker an image hash is generated, please copy it and execute:

```
docker run ^paste the hash here^
```

Otherwise instead of hash you can use the name of an image. The `docker run` command by default searches on https://hub.docker.com/ for an image and downloads locally to your machine.

Some common execution patterns are
```
docker run --name ^a representive nave for the container^ --link ^a container running a database^ -e ^param_1^=^value1^... -e ^param_n^=^valuen^ ^hash_or_a_name_from_docker_hub^
```
Please keep in mind these parameters for a fast reference:

Param | Explanation
---- | ---
-ti | A useful parameter when you run something interactive on a docker container
-t | Just to see the output of the running software inside the docker container
-d | To run the container as docker daemon

Also you can see extra options by typing:
```
docker run --help
```

Also is recommended to use docker-compose for running your container. For more info look below on [Docker Compose](#docker-compose) section.

# How to keep the data are stored on each docker image after I re-run a docker image into a container.

As you noticed when a docker container is terminated and is run again it losses all the stored data. In order to keep the data the **VOLUME** mechanism is used.

On your Dockerfile please export all the directories that keep the data that you want either to be visible from other containers or to be kept on host and used again on the next container execution.

On Dockerfile this can be specified via:

```
VOLUME ^full directory path^
```

And on `docker run` command you use the `-v` parameter to specify the volume, for example:
On a Dockerfile we have:

```
VOLUME /var/log/
```
Then by running:

```
docker run -v /home/user/docker_logs/my_docker:/var/log/ ^an_image^
```
We can see all the contents of **image's** `/var/log` inside the **your machine's/host's** `/home/user/docker_logs/my_docker` path

Please **DO** have a look on this: https://docs.docker.com/engine/tutorials/dockervolumes/

## Docker-compose & volumes
On docker `compose.yml` you can noun volumes like that:

```yml
volumes:
 - '^local_path^:^remote_path^:^flags^'
```
Where:

* __^local_path^__ : Path of the folder located in the Hosts's filesystem.
* __^remote_path^__ : Path on Image's filesystem tha has been exposed as `VOLUME` in dockerfile
* __^flags^__ : An __optional__ parameter that affect the permisions on the local folder that the volume has been mounted. Please look the table bellow:
 
   Flag | Description
   --- | ---
   ro | The volume has been mounted with read only permissions.
   Z | The volume is mounted with the hosts's filesystem permissions.

# Networking

Most, if not all the times, your application will be needed to communicate with network. Therefore you must specify the port that your application is running. On Dockerfile this can be done via `EXPOSE` entry.

Doe example on a webserver or a web application you may want to be able to get connected via port 80 therefore on your Dockerfile you specify:

```
EXPOSE 80
```

And you run:

```
docker run -p 8000:80 ^your_image^
```

So on your browser just by typing http://0.0.0.0:8000 you automatically get the webpage that is served by the webserver running inside your docker container.

# Docker Compose

## Install

To install docker compose is recomended to use python's `pip` command:
```
sudo pip install docker-compose
```
(If command above is run with root privileges you can ommit the `sudo`)

## Tutorials

After successfull install a `docker-compose.yml` file must be created that has a specific syntax. For more info look the following **live** docker-compose.yml files
* Moodle running with mariadb: https://github.com/ellakcy/moodle-compose/blob/master/docker-compose.yml
* Wordpress with piwik solution: https://github.com/ellakcy/piwik-with-wordpress

And of course you can see the https://docs.docker.com/compose/ for a complete tutorial.

Also just by typing `docker-compose` to your command line you will also get help.

## Enviromental Parameters
When specifying on `docker-compose.yml` values that look like `$SOMEVAR` (starting with a dollar sign) on a GNU/Linux or similar environment please run docker-compose via `env` command.

For more info about `env` command please type:
```
man env
```
To your terminal/console environment.

Also inside the `Dockerfile` you can specify an in-container enviromental variable using `ENV` and run the container as:

```
docker run -e ^VARIABLE_NAME^ container_name
```

# Running web applications inside Docker containers

For using docker for web applications, is recomended to just `EXPOSE` port *80* or any other Http listening port such as *449* or *8080* and then use another web server such as nginx as a reverse proxy to handle the incoming http or https connections. More info can be found on:

* [[SSL Nginx reverse proxy on Debian Based Distributions]]
* [Apache as reverse proxy](https://www.digitalocean.com/community/tutorials/how-to-use-apache-http-server-as-reverse-proxy-using-mod_proxy-extension)

Also keep in mind to modify appropriately the application to accept connections via a reverse proxy. Furthermore when you need to specify a url of the application:

* For **Development** purposes use the format http://0.0.0.0:^mapped_port^.
* For **Production** please specify your website's url that wants to get served by container.

# Database containers

When running a database containers you must expose the following volumes:

Container Name | Documentation Url | Volumes
--- | --- | ---
mysql | https://hub.docker.com/_/mysql/ | /var/lib/mysql
mariadb | https://hub.docker.com/_/mariadb/ | /var/lib/mysql

Also when running on production mysql is recommended to run it like that:

```
docker run mysql -e MYSQL_RANDOM_ROOT_PASSWORD=yes -e MYSQL_ONETIME_PASSWORD=yes -e MYSQL_USER=^a_user^ -e MYSQL_PASSWORD=^a_password^ -e MYSQL_DATABASE=^a database name^ mysql
```

Same applies for mariadb:

```
docker run mysql -e MYSQL_RANDOM_ROOT_PASSWORD=yes -e MYSQL_ONETIME_PASSWORD=yes -e MYSQL_USER=^a_user^ -e MYSQL_PASSWORD=^a_password^ -e MYSQL_DATABASE=^a database name^ mariadb
```
# Use Database to your container

Sometimes you need to wait till the database to start in order to perform an action eg. to setup the application or even start it. In order to acheive that please do the following:

## Mysql and/or Mariadb
1. Install mysql client.

2. On your entrypoint script please do the following:
```
  while ! mysqladmin ping -h^DB_HOST^ -P ^DB_PORT^ --silent; do
      echo "Connecting to ^DB_HOST^ Failed"
      sleep 1
  done
```
Where:
* **^DB_HOST^**: The Database Host
* **^DB_PORT^**: The Database Port

## Postgresql:

1. Install psql

2. On your entrypoint script please do the following:

```
while ! pg_isready -h ^DB_HOST^ -p ^DB_PORT^ > /dev/null 2> /dev/null; do
    echo "Connecting to ^DB_HOST^ Failed"
    sleep 1
  done
```
Where:
* **^DB_HOST^**: The Database Host
* **^DB_PORT^**: The Database Port

# Let other people use your built image. Uploading to docker hub

Create an user account on https://hub.docker.com/ and login. On the dashboard you will see on the up-right corner a dropdown menu that is says your username please copy that name and on a console run:

```
docker login -u ^paste_the_string_you_copied_from_dashboard_here^ -p ^your_password_you_use_for_login_to_dashoard^
```
Please keep in mind that when you login via command line to docker hub you keep the same password but the username is specified on the dashboard during the registration.

Afterwards read [here](https://docs.docker.com/docker-hub/repos/) for more info.

In other words you must use the following workflow:

1. Run your freshly build image
2. Commit using the appropriate tag
3. Push it using the appropriate tag

# Put your image on a Diet:

An image takes some space and is easy to exhaust all the available disk space if running multiple images. Therefore your images should be as small as possible.

To do that follow these tips to have the smallest available docker image:

1 Use the `alpine` based images as your bade image. If not an option then try the `slim` ones, defore trying to use anything else.

2 Put All `ENV` entries in one line like that:
  ```
   ENV \
       ENV_VAR1="" \
       ENV_VAR2="" \
       ....
       ENV_VARN=""
  ```
3 Try to put anything in an Enormous `RUN` section eg:
  ```
   RUN apt-get update && apt-get install -y \
    aufs-tools \
    automake \
    build-essential \
    curl \
    dpkg-sig \
    libcap-dev \
    libsqlite3-dev \
    mercurial \
    reprepro \
    ruby1.9.1 \
    ruby1.9.1-dev \
    s3cmd=1.1.* \
    && rm -rf /var/lib/apt/lists/*
  ```
4 Clean up anything unessesary, always uninstall unwated files and packages in the **SAME** `RUN` section
  A simple template to use for **Debian** based images:

  ```docker
   RUN apt-get update && apt-get install package1 package2 unwanted_package &&\
       #Some other stuff go here
       apt-get purge unwanted_package && apt-get autoremove && apt-get autoclean && && rm -rf /var/lib/apt/lists/*
  ```

  Also for **alpine** based images:

  ```docker
   RUN apk add --update package1 package2 unwanted_package &&\
       #Do stuff here
       apk del unwanted_package &&\
       rm -rf /var/cache/apk/*
  ```
  (Please replace **package1** , **package2** **unwanted_package** with the packages you want)

Also have a read on: https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices

# Clean unwanted images:

If you are a sysadmin of you are forded to do syadmin job ;) or just experimenting with docker images. then you can remove all the unwanted images by doing these 2 simple steps:

1 List all images via:

  ```
   docker images
  ```

2 Then run:

  ```
    docker rmi ^image_name^
  ```

With that you can same HUGE disk space, no kidding.

# Cheatsheet

When Developing your custom image the following commands may be found helpfull.

Command | Description
--- | ---
docker rm $(docker ps -a \| awk "{print $1}") | We delete all non running containers
docker stop $(docker ps -a \| awk "{print $1}") | We stop all running containers
docker-compose ps \| awk '{print $1}' | List the name of the services generated by a docker compose*.
docker ps \| grep $(docker-compose ps \| grep ^name^ \| awk '{print $1}') \| awk '{print $1}' | Get the id requires for `docker exec` of a service having ^name^ generated by docker compose*.
docker ps \| grep $(docker-compose ps \| awk '{print $1}') | List a detailed info about services generated by a docker compose*.
docker exec ^docker_name_or_tag^ ^command^ | To exec a command inside a docker container
export TERM=xterm | When inside a container with bash and you need to execute nano and for some reason does not start
docker rm $(docker ps -q -f status=exited);docker rmi $(docker images -f "dangling=true" -q) | Clear unwanted images and containers in order to save some disk space.
docker rmi $(docker images \| awk '{print $1}') | To remove ALL images from your machine regardless if are being used or not.
docker images ^image_name^ \| sed -n 2p \| awk '{print $3}' | To get the latest image id of a specific image

\* requires to `cd` to the directory containing a desired `docker-compose.yml`

# Tips:

1 When you change configuration in a docker-compose based solution (eg. https://mailcow.email/) after run:
  ```
  docker-compose stop && docker compose up -d
  ```

2 In order to keep minified your image pelase use alpine-based ones.

3 You can use these commands to remove unwanted packaged to alpine-based images:
   ```
    apk del ^packages^ &&\
    rm -rf /var/cache/apk/*
   ```
4 When you want manually to run newer versions of the images then is recomended to run:
  
  ```
    docker-compose rm && docker-compose up
  ``` 
  Or for **production** use:

  ```
    docker-compose stop && docker-compose rm && docker-compose up -d
  ``` 
  Also this is usefull to clean named containers during image building via docker-compose.

5 An alternative way to remove unwanted images over a docker-compose build is
  
  ```
   docker-compose down
  ```
  Also there is the following options as well:

  * `-v` to remove any volumes
  * `-rmi all` to remove all the images 
