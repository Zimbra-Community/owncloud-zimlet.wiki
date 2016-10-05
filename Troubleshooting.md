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

## Check the server log
Look `/opt/zimbra/log/mailbox.log` most of the times it offers clues.

## ZAL SOAP Unknown Exception: javax.net.ssl.SSLProtocolException: handshake alert: unrecognized_name
You can work around this by disabling SNI, `nano /opt/zimbra/conf/localconfig.xml` and add to the `mailboxd_java_options` value `-Djsse.enableSNIExtension=false`. Issue a `zmcontrol restart`.

## SunCertPathBuilderException: unable to find valid certification path to requested target
Your SSL certificate is not trusted because missing certification path. For example for Comodo:
https://wiki.zimbra.com/wiki/Installing_a_Comodo_SSL_Certificate_on_Zimbra_Collaboration


For 8.7:

     [root@myzimbra ~]# /opt/zimbra/common/bin/keytool -import -alias new -keystore /opt/zimbra/common/etc/java/cacerts -storepass changeit -file /root/comodo.crt