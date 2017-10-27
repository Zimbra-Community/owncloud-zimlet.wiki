# Configuring Collabora / Libre Office Online (lool)
Collabora is an online editor, similar to Google Docs, but then in Nextcloud. It is not very stable this way, you have been warned.

Please note that there is no way yet to use Collabora behind a reverse proxy or to install Collabora on a different server than Nextcloud. This means you either need to use a non standard port for Nextcloud (aka not 443) or give a separate external IPv4 address to the server.

Collabora needs to have valid SSL certifcates installed, also from localhost-to-localhost communication. No proper SSL/DNS means Collabora will not work.


Follow the instructions from [[https://www.collaboraoffice.com/code/|collaboraoffice.com/code]] carefully.

## Add repo

      # import the signing key
      wget https://collaboraoffice.com/repos/CollaboraOnline/CODE-centos7/repodata/repomd.xml.key && rpm --import repomd.xml.key
      # add the repository URL to yum
      yum-config-manager --add-repo https://collaboraoffice.com/repos/CollaboraOnline/CODE-centos7
      # perform the installation
      yum install loolwsd CODE-brand

      If you do not have config manager:
      nano /etc/yum.repos.d/collaboraoffice.com_repos_CollaboraOnline_CODE-centos7.repo 
      [collaboraoffice.com_repos_CollaboraOnline_CODE-centos7]
      name=added from: https://collaboraoffice.com/repos/CollaboraOnline/CODE-centos7
      baseurl=https://collaboraoffice.com/repos/CollaboraOnline/CODE-centos7
      enabled=1

## Configure SSL
Normally you will see something like localhost.pem or so, replace as below.

      nano /etc/loolwsd/loolwsd.xml
        <cert_file_path desc="Path to the cert file" relative="false">/etc/ssl/private/hivos_org.crt</cert_file_path>
        <key_file_path desc="Path to the key file" relative="false">/etc/ssl/private/hivos_org.key</key_file_path>
        <ca_file_path desc="Path to the ca file" relative="false">/etc/ssl/private/hivos_org.ca-bundle</ca_file_path>

## Systemd

      systemctl start loolwsd.service    
      systemctl enable loolwsd.service    

## Apache config
Append to the Nextcloud Apache config and restart Apache. And make sure to have the SSLCertificateChainFile!!

        ...
          SSLCertificateFile /etc/ssl/private/any.hivos.org.crt
          SSLCertificateKeyFile /etc/ssl/private/any.hivos.org.key
          SSLCertificateChainFile /etc/ssl/private/hivos_org.ca-bundle.crt
        ...
       # Encoded slashes need to be allowed
        AllowEncodedSlashes NoDecode
       # Container uses a unique non-signed certificate
        SSLProxyEngine On
        SSLProxyVerify None
        SSLProxyCheckPeerCN Off
        SSLProxyCheckPeerName Off
       # keep the host
        ProxyPreserveHost On
       # static html, js, images, etc. served from loolwsd
       # loleaflet is the client part of LibreOffice Online
        ProxyPass           /loleaflet https://127.0.0.1:9980/loleaflet retry=0
        ProxyPassReverse    /loleaflet https://127.0.0.1:9980/loleaflet
       # WOPI discovery URL
        ProxyPass           /hosting/discovery https://127.0.0.1:9980/hosting/discovery retry=0
        ProxyPassReverse    /hosting/discovery https://127.0.0.1:9980/hosting/discovery
       # Main websocket
        ProxyPassMatch "/lool/(.*)/ws$" wss://127.0.0.1:9980/lool/$1/ws nocanon
       # Admin Console websocket
        ProxyPass   /lool/adminws wss://127.0.0.1:9980/lool/adminws
        # Download as, Fullscreen presentation and Image upload operations
        ProxyPass           /lool https://127.0.0.1:9980/lool
        ProxyPassReverse    /lool https://127.0.0.1:9980/lool

## Enable Collabora Online app in Nextcloud
After installing the App, that is under Apps -> Office tools. Enable it under the Admin section, the Collabora Online server is https://yourdomain.com.
