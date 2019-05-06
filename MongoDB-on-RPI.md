How to install MongoDB on Raspberry Pi is detailed in [here](https://andyfelong.com/2019/01/mongodb-3-2-64-bit-running-on-raspberry-pi-3-with-caveats/) 

reference [andyfelong.com](https://andyfelong.com/2019/01/mongodb-3-2-64-bit-running-on-raspberry-pi-3-with-caveats/)

Cheatsheet [opentechguides.com](https://www.opentechguides.com/how-to/article/mongodb/118/mongodb-cheatsheat.html)
## The basic installation steps are

* get and install the Debian buster image on a microSD Card
* boot the R-Pi 3 under Debian buster
* update the OS via “update” and “upgrade”
* install MongoDB via “apt-get install”
* configure memory and swap
* test out your configuration
* put data into MongoDB database(s)
* enjoy!




## Detailed instruction

The login (as mentioned on the Debian Wiki) is “root” with the password, “raspberry.”  After login, do the customary update/upgrade as “root”:

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get dist-upgrade`

`sudo reboot`

`sudo apt-get install mongodb`

Test MongoDB 

`sudo systemctl status mongodb.service`

Open MongoDB shell

`mongo`


### Skip the following steps if you do not run into error
There are a few steps to complete before running MongoDB.  MongoDB will run without these but you will probably encounter issues. You will need to do these after every reboot, unless you create a script 😉  So, configure kernel memory allocation per MongoDB recommendations:

`cat /sys/kernel/mm/transparent_hugepage/enabled`

`echo 'never' > /sys/kernel/mm/transparent_hugepage/enabled`

`cat /sys/kernel/mm/transparent_hugepage/enabled`

`echo 'never' > /sys/kernel/mm/transparent_hugepage/defrag`

`cat /sys/kernel/mm/transparent_hugepage/defrag`

MongoDB needs a fair amount of memory to work with — especially if you want to import or export (or “dump” or “restore”).  Until I created a swap space, I encountered a few hangs and/or significant slow-downs.  The R-Pi 3 only has 1GB of RAM so I suggest making a 2GB swap space:

touch /tmp/theswap
chmod 600 /tmp/theswap
dd if=/dev/zero of=/tmp/theswap bs=1M count=2048
mkswap /tmp/theswap 
swapon /tmp/theswap

You can now start-up MongoDB:

service mongodb start

and check status:

service mongodb status

you can stop with:

service mongodb stop

If you want to run MongoDB utilities from another computer with the “target” being a DB on the R-Pi 3.  Make sure you enable remote connections on the R-Pi.  Edit the /etc/mongodb.conf file and change the “bind-ip” to:

bind_ip = 0.0.0.0

This will enable connections from any IP address. For example, my R-Pi has the IP address of 10.0.0.187.  I could restore a DB “dump” directory from my Macintosh running MongoDB 3.6 via:

mongorestore --host 10.0.0.187

You can import a JSON DB from your local host to the R-Pi via:

mongoimport --host 10.0.0.187 --db bldata --collection images --file bl_images.json 

The “mongo” shell works well and I have not experienced any issues:

$ mongo
MongoDB shell version v3.4.18
connecting to: mongodb://127.0.0.1:27017
MongoDB server version: 3.4.18
Welcome to the MongoDB shell.
> show databases;
ProdLogs  0.002GB
bldata    0.560GB
local     0.000GB
> use bldata;
switched to db bldata
> show collections;
images
> db.stats();
{
"db" : "bldata",
"collections" : 1,
"objects" : 1637919,
"avgObjSize" : 977.5499405037734,
"dataSize" : 1601147621,
"storageSize" : 584765440,
"numExtents" : 0,
"indexes" : 1,
"indexSize" : 16314368,
"ok" : 1
}
>
Note:  Your mileage may vary!  I do NOT recommend using this configuration in a production environment.  Debian buster for Raspberry Pi 3 is NOT officially released.

