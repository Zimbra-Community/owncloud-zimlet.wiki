Get a copy of the source and run build.sh:

      [root@myzimbra ~]# yum install -y git 
      [root@myzimbra ~]# apt-get -y install git
      [root@myzimbra ~]# cd ~
      [root@myzimbra ~]# rm owncloud-zimlet -Rf
      [root@myzimbra ~]# git clone https://github.com/Zimbra-Community/owncloud-zimlet
      [root@myzimbra ~]# cd owncloud-zimlet
      [root@myzimbra owncloud-zimlet]# git checkout <version number here>
      [root@myzimbra owncloud-zimlet]#./build.sh <version number here>
      
Where < version number here > is something like 0.1.9, see https://github.com/Zimbra-Community/owncloud-zimlet/tags for options.