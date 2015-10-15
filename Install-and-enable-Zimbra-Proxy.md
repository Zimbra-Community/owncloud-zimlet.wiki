, check if your proxy is actually proxying your Zimbra web interface, this is what you should see:

    [root@myzimbra ~]# netstat -tulpn | grep :443
    tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      pid/nginx: master 

If you see something else for example java, then your proxy is NOT working and you 

    tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      pid/java
