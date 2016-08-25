If you have trouble connecting to your DAV server, e.g. wrong SSL certificate or unsupported NGINX proxy.
Add a reverse proxy on your Zimbra to access your DAV server. Open the template file and add the 
/owncloud location before the final }.

    [root@myzimbra ~]# nano /opt/zimbra/conf/nginx/templates/nginx.conf.web.https.template
    location /owncloud/ {
        proxy_pass https://owncloud.example.com/owncloud/;
    }

then do : zmproxyctl restart

## Example configuration
![Example configuration](https://raw.githubusercontent.com/wiki/Zimbra-Community/owncloud-zimlet/example-properties.png)
