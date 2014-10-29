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

