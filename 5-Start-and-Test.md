### Verify RADOS connection
```
# this should give not output in the beginning and no error
rados --id diamond -p diamond-data ls
raods --id diamond -p diamond-metadata ls
```
### Start XRootD service
Start the service for the first time on each XRootD gateway/OSD
```
service xrootd start
Starting xrootd (xrootd, diamond):   
```
Check that it is still running
```
service xrootd status
[default] xrootd (pid  7813) is running...
```
In case of problems inspect the log file
```
tail -100  /var/log/xrootd/xrootd.log
```
### Create a VO entry directory
We want to create the /atlas directory for uid=10763 and group=1307.
Run on one of the XRootD gateway machines
```
xrdfs localhost mkdir "/atlas/?owner=10763&group=1307"
```
We want to the read/writable for uid=10763 and readable for group=1307 and others (HTTP):
```
xrdfs localhost chmod /atlas/ rwxr-x-rx
```

Now you can start to use /atlas/ from remote machines if you have uid=10763 for writing and if you are member of group=1307 for reading.

### Upload a file
With the configured group credential upload a file
```
xrdcp /etc/passwd root://<gateway>//atlas/myfile
```
Try to download the file
```
xrdcp root://<gateway>//atlas/myfile - 
```

Try to read the file via HTTPS in a browser:
```
URL = http://<gateway>//atlas/myfile
URL = https://<gateway>//atlas/myfile
```

### Browse the namespace
```
xrdfs localhost ls [-l] /atlas/
```

### Upload files with non-default object chunking
(default is 128M at time of writing) e.g. for 16M objects you write
```
xrdcp /tmp/myfile "root://<gateway>>//atlas/myfile?diamond.stripe=16M"
```




