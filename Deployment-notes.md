# Deploy wordpress with piwik solution:

## First Deployment
Just follow the notes provided in: 
https://github.com/ellakcy/piwik-with-wordpress

## Get new changes and wordpress updates:
Run the following commands:

```
cd /opt/piwik-with-wordpress
sudo git pull origin master
sudo ./stop.sh
sudo ./start.sh
````

With that you can update and get any changes regarding wordpress.

## In case the site is down
Try to stop all running containers
```
sudo docker stop $(docker ps -a | awk '{print $1}')
```
Afterwards run `sudo ./start.sh` to rerun it. It may need to be repeated multiple times.