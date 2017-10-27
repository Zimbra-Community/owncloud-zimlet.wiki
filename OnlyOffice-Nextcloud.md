Here is an idea to roll OnlyOffice online document editing with 
Nextcloud. 

It is based on a VM with port 443 and 8443 exposed on a separate IP and
domain name.

The VM is kickstarted and the SSL certificate is generated from Let's Encrypt.
Why? Because let's encrypt does include a working certificate chain AND
removes weak ciphers from the cert. This results in less configuration,
or you can say OnlyOffice does not work with weak ciphers, broken chains
and or wildcard certs.

https://github.com/Zimbra-Community/pgp-zimlet/blob/stable/kvm/centos7-ext4.cfg

      yum groupinstall "Basic Web Server"
      systemctl start httpd

      yum install certbot
      yum install certbot-apache
      certbot --apache

       - Congratulations! Your certificate and chain have been saved at:
         /etc/letsencrypt/live/onlyoffice.barrydegraaff.tk/fullchain.pem
         Your key file has been saved at:
         /etc/letsencrypt/live/onlyoffice.barrydegraaff.tk/privkey.pem

Apache stays on port 443, because that works with Let's Encrypt.

      yum -y install docker
      systemctl enable docker
      systemctl start docker

https://github.com/ONLYOFFICE/Docker-DocumentServer

      mkdir -p /app/onlyoffice/DocumentServer/data/certs/
      cp /etc/letsencrypt/live/onlyoffice.barrydegraaff.tk/fullchain.pem       /app/onlyoffice/DocumentServer/data/certs/onlyoffice.crt
      cp /etc/letsencrypt/live/onlyoffice.barrydegraaff.tk/privkey.pem       /app/onlyoffice/DocumentServer/data/certs/onlyoffice.key
      cd  /app/onlyoffice/DocumentServer/data/certs/
      openssl dhparam -out dhparam.pem 2048

      [root@onlyoffice ~]# ls /app/onlyoffice/DocumentServer/data/certs/
      dhparam.pem  onlyoffice.crt  onlyoffice.key  onlyoffice.pem


      firewall-cmd --add-port=8443/udp --permanent
      firewall-cmd --add-port=8443/tcp --permanent
      firewall-cmd --reload

      #Remove all running containers, there should be none
      docker rm -f $(docker ps -a -q) 

      docker run -i -t -d --restart always --name onlyoffice-document-server -p 8443:443     -v /app/onlyoffice/DocumentServer/data:/var/www/onlyoffice/Data  onlyoffice/documentserver

Now you can look at https://onlyoffice.barrydegraaff.tk:8443/welcome/ 
and see the Document Server running. Install and configure `OnlyOffice` app under
Office apps in Nextcloud and configure under Admin, the server url.
Done!