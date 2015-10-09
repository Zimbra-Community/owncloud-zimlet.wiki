In case your ownCloud is installed in a different location (not /owncloud), for example `/oc` or `/mycloud` use those locations **and configure the global configuration and install in config_template.xml.**

    [root@myzimbra ~]# nano /opt/zimbra/conf/nginx/templates/nginx.conf.web.https.default.template
    location /oc/ {
        proxy_pass https://owncloud.example.com/oc/;
    }
    [root@myzimbra ~]# nano  /opt/zimbra/zimlets-deployed/_dev/tk_barrydegraaff_owncloud_zimlet/config_template.xml
    <property name="proxy_location">/oc</property>
    
### onwCloud installed directly in https://yourdomain.com/
In case your ownCloud is installed direclty under your domain https://yourdomain.com/ and  not https://yourdomain.com/owncloud you will have to add that location to your Apache configuration and restart Apache. The following example is for Apache on CentOS 7. If you run another distro take a look at the [configuration file](https://raw.githubusercontent.com/barrydegraaff/owncloud-zimlet/master/owncloud/owncloud-custom.conf).

    [root@owncloud1 ~]# cd /etc/httpd/conf.d/
    [root@owncloud1 ~]# rm -Rf owncloud-custom.conf
    [root@owncloud1 ~]# wget https://raw.githubusercontent.com/barrydegraaff/owncloud-zimlet/master/owncloud/owncloud-custom.conf
    [root@owncloud1 ~]# systemctl restart httpd