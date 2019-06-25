**Q1**. When you deploy Flowgate and find that you cannot login. The webpage report `"Failed to load resource: the server responded with a status of 500 ()"`.

This is cause by the data was not initialized correctly. 
Solution:

1. Login into the Flowgate server, change to the Flowgate directory.
2. Execute the follow commands
```
   #> sudo docker-compose -f maven-docker-build/docker-compose.run.images.yml down
   #> sudo rm -r /opt/vmware
   #> sudo bash flowgate_init.sh
```
3. Start Flowgate by 
```
  #> sudo bash flowgate_run.sh
```
**Q2**. When building from Source code, you find that it report timeout error.

Solution:
Please check you network be able to connect to ubuntu repo site and docker hub. It will sync package from Ubuntu repo and download images from docker hub.

**Q3**. When run flowgate_init.sh, you get `"Flowgate Initialize Data Failed"`.

This is caused by the Couchbase doesn't start up correctly on time. 

Solution: 
```
   $ rm -r /opt/vmware
   $ sudo bash flowgate_init.sh
   $> sudo bash flowgate_run.sh
```
**Q4**. When you compile it from source code , please make sure the nodejs version is 10.0.0 or higher.