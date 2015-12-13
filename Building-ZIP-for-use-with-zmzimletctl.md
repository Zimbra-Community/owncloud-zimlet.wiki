Get a copy of the source and run build.sh:

      [root@myzimbra ~]# yum install -y git 
      [root@myzimbra ~]# apt-get -y install git
      [root@myzimbra ~]# cd ~
      [root@myzimbra ~]# rm owncloud-zimlet -Rf
      [root@myzimbra ~]# git clone https://github.com/Zimbra-Community/owncloud-zimlet
      [root@myzimbra ~]# cd owncloud-zimlet
      [root@myzimbra owncloud-zimlet]# git checkout 0.1.9
      [root@myzimbra owncloud-zimlet]#./build.sh 0.1.9
      
Where 0.1.9 is the version number you are building.