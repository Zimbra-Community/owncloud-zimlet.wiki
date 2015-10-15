Please note that wiki pages are provided as a best effort, the steps here may or may not work for you and YOU are responsible for your servers well being.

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

    [root@myzimbra ~]# yum list installed zimbra*
    ...
    Installed Packages
    zimbra-apache.x86_64                                    8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-apache-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64   
    zimbra-core.x86_64                                      8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-core-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64     
    zimbra-ldap.x86_64                                      8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-ldap-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64     
    zimbra-memcached.x86_64                                 8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-memcached-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64
    zimbra-mta.x86_64                                       8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-mta-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64      
    zimbra-proxy.x86_64                                     8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-proxy-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64    
    zimbra-store.x86_64                                     8.6.0_GA_1153.RHEL7_64-20141215151110                                  @/zimbra-store-8.6.0_GA_1153.RHEL7_64-20141215151110.x86_64    

    root@ubuntu14-zcs:/etc# dpkg -l | grep -i zimbra
    ii  zimbra-apache                         8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-core                           8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-dnscache                       8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-ldap                           8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-logger                         8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-memcached                      8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-mta                            8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-proxy                          8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-snmp                           8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-spell                          8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy
    ii  zimbra-store                          8.6.0.GA.1153.UBUNTU14.64     amd64        Best email money can buy

You should see `zimbra-proxy` and `zimbra-memcached` packages in the list of Installed Packages.

If this is not the case, you should download the Zimbra installer, follow all the steps needed to install/upgrade Zimbra as you can find in the release notes. Even if you are on the latest version you should run the installer again and select to install proxy and memcached in the install menu:

    Install zimbra-memcached [Y] Y
    Install zimbra-proxy [Y] Y

After installation you still need to enable the proxy, please read-on. Don't forget to reinstall patches.


## Check if your proxy is actually proxying your Zimbra web interface
Even if you installed Zimbra Proxy, it may not be configured to proxy your Zimbra web interface.

Please check with netstat if nginx is running on port 443:

    [root@myzimbra ~]# netstat -tulpn | grep :443
    tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      pid/nginx: master
    #this is good! 

    tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      pid/java
    #this is NOT good!

If you get nginx than it's all good, do you see java, then your proxy is NOT working and you need to configure:

    su zimbra
    cd ~/
    ./libexec/zmproxyconfig -e -w -o -a 8080:80:8443:443 -x https -H `zmhostname`
    zmcontrol restart

You should now be able to see your ownCloud login page under the same domain as your Zimbra server: https://zimbraserver.example.com/owncloud/ please continue with the regular install guide.

If you are still having troubles, file a Github issue or go to the #zimbra on freenode.