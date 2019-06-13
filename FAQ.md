Q1. "Failed to load resource: the server responded with a status of 500 ()".
If you get the above error, you can try:
```
   $ rm -r /opt/vmware
   $ sudo bash flowgate_init.sh
```
Q2. When building from Source code, you get "Err:1 http://archive.ubuntu.com/ubuntu xenial InRelease
  Temporary failure resolving 'archive.ubuntu.com'
"
```
   $ vim /etc/resolv.cnf
```

Q3. When run flowgate_init.sh, you get `Flowgate Initialize Data Failed`.
```
   $ rm -r /opt/vmware
   $ sudo bash flowgate_init.sh
```

