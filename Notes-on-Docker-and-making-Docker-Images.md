#What is docker
Docker is the technology that allows you to isolate the execution of applications into separate, portable and scalable execution environments having minimum affect on the mail system. You can consider them as lightweight virtual machines.

#How can I install it to my system:
Please have a look on: https://docs.docker.com/engine/installation/

#How a Docker image is created:
All images are described by a specific file names *Dockerfile* having a specific syntax. For the syntax please have a look at: https://docs.docker.com/engine/reference/builder/ . 
For authoring Dockerfiles [Atom](http://atom.io) editor with [language-docker](https://atom.io/packages/language-docker) plugin.

After authoring the Dockerfile you can build it by running the following commands (on a GNU/Linux or similar environment):
```
cd ^where_is_dockerfile stored^
docker build --no-cache .
```
