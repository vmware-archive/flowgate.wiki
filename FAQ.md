**Q1**. `"Failed to load resource: the server responded with a status of 500 ()"`.
If you get the above error, you can try:
```
   $ docker-compose -f maven-docker-build/docker-compose.run.images.yml down
   $ rm -r /opt/vmware
   $ sudo bash flowgate_init.sh
```
**Q2**. When building from Source code, if you get `"Err:1 http://archive.ubuntu.com/ubuntu xenial InRelease"`.
```
It's network connection problem.You can check your machine's `/etc/resolv.conf`.
```

**Q3**. When run flowgate_init.sh, you get `"Flowgate Initialize Data Failed"`.
```
   $ rm -r /opt/vmware
   $ sudo bash flowgate_init.sh
```