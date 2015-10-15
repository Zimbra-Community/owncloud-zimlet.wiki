## Check if Zimbra Proxy is running

      [root@myzimbra ~]# su zimbra
      [zimbra@myzimbra root]$ zmcontrol status
      Host myzimbra.com
	   ldap                    Running
	   mailbox                 Running
	   memcached               Running
	   mta                     Running
	   opendkim                Running
	   proxy                   Running
	   service webapp          Running
	   stats                   Running
	   zimbra webapp           Running
	   zimbraAdmin webapp      Running
	   zimlet webapp           Running
	   zmconfigd               Running

Please make sure `proxy` is `Running`. If proxy is not running try to start it with `zmcontrol restart` or `zmproxyctl start`. If it does not work, read the rest of this wiki.


## Did you install Zimbra Proxy?






, check if your proxy is actually proxying your Zimbra web interface, this is what you should see:

    [root@myzimbra ~]# netstat -tulpn | grep :443
    tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      pid/nginx: master 

If you see something else for example java, then your proxy is NOT working and you 

    tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      pid/java