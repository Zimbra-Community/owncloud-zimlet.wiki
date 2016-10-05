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

### Get the SSL cert of ANY online server

If you do not know how to get your SSL cert and chain, but it is configured on an ownCloud instance you can download the cert chain from there, convert it and import it in java. Use a linux distro if you want easy access to openssl.

First open your browser, in this case Google Chrome, click the green lock (in the addressbar on the left) -> details -> View certificate -> Details -> Export. In the save-as prompt set the type to `Base64-encoded ASCII, certificate chain`.

![view cert in chrome](https://raw.githubusercontent.com/wiki/Zimbra-Community/owncloud-zimlet/get-cert-from-online-server.png)

Using openssl convert the downloaded file to proper format:

     openssl x509 -outform der -in -.inova.com.br -out your-cert.crt

Then import it in Zimbra (8.7):

     /opt/zimbra/common/bin/keytool -import -alias new2 -keystore /opt/zimbra/common/etc/java/cacerts -storepass changeit -file /root/your-cert.crt

After a `zmcontrol restart`, you should be good to go.