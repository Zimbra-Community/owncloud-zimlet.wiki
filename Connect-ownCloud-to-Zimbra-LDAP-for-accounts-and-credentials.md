# Find the LDAP bind user on ZImbra

      https://wiki.zimbra.com/wiki/Ajcody-Server-Topics#LDAP_Topics
      zimbra$ source ~/bin/zmshutil 
      zimbra$ zmsetvars 
      echo $zimbra_ldap_password
      echo $zimbra_ldap_userdn
      echo ldapsearch -x -H $ldap_master_url -D $zimbra_ldap_userdn -w $zimbra_ldap_password "mail=admin*"

# Enable ownCloud LDAP app

      Server:         your server ip
      Port:           389
      Bind DN:        uid=zimbra,cn=admins,cn=zimbra [from above]
      Bind Password:  [from above]
      Users DN:       ou=people,dc=example,dc=com

# ownCloud LDAP app expert tab:

      Internal Username Attribute:  uid
      UUID Attribute for Users:     <empty>

Hit `Clear Username-LDAP User Mapping` button.