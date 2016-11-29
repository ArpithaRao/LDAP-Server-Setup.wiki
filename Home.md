Welcome to the LDAP-Server-Setup wiki!

##Step 1

For all the entires in the ldif to get added successfully we need to add olcAccess property to dn:olcDatabase={2}hdb,cn=config. This enables us to modify the database. Therefore download the file olcAcess_property.ldif in /etc/openldap and execute the below command from this directory:

ldapmodify -Y EXTERNAL -H ldapi:/// -f olcAcess_property.ldif

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

modifying entry "olcDatabase={2}hdb,cn=config"

Content of the olcAccess_Property.ldif:

dn: olcDatabase={2}hdb,cn=config
changetype: modify
replace: olcAccess
olcAccess: {0}to *
  by dn.base="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" write
  by * none
  
  #To not get the error ldap_add: Insufficient access (50)
  #  additional info: no write access to parent
  #
  #This is because the line continuation in the ldif file removes the first space and the attribute is considered to be: 
  #{0}to *by dn.base="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" writeby * none (which is invalid)
  #So, put an extra space in front of the line continuations:as done above

##Step 2

Import the schema directory_structure.ldif using ldapAdd command or through JXplorer client.

a) Now import the actual directory structure of directory_structure.ldif by executing the below ldapadd command from its location and verify the entry being added:

 #ldapadd -x -D cn=Manager,dc=example,dc=com -w password -f directory_structure.ldif
 
SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0
adding new entry "dc=example,dc=example,dc=com"
adding new entry "ou=example,dc=example,dc=example,dc=com"
...


The example of the directory_structure.ldif would be as below:

dn: dc=example,dc=com
dc: example
o: example
objectclass: dcObject
objectclass: organization

dn: dc=example,dc=example,dc=com
dc: example
o: example
objectclass: dcObject
objectclass: organization
objectclass: top

dn: ou=example,dc=example,dc=example,dc=com
objectclass: organizationalUnit
objectclass: top
ou: example

##Step 3

The "ppolicy" module is dynamic, we have to make sure it's included in the list of run-time modules. The default CentOS install does not have any, so make sure to turn on modules, by executing the below ldapadd command from ppolicy_module.ldif location and verify the entry being added:

ldapadd -Y EXTERNAL -H ldapi:/// -f ppolicy_module.ldif

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

adding new entry "cn=Module{0},cn=config"

The content of the ppolicy_module.ldif is below:

dn: cn=Module{0},cn=config
objectClass: olcModuleList
cn: Module{0}
olcModuleLoad: ppolicy

##Step 4

Import the below basic schemas in /etc/openldap/schema by executing below ldapadd commands form this directory and verify the respective entries being added:

ldapadd -Y EXTERNAL -H ldapi:/// -f ppolicy.ldif

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

adding new entry "cn=ppolicy,cn=schema,cn=config"

ldapadd -Y EXTERNAL -H ldapi:/// -f openldap.ldif

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

adding new entry "cn=openldap,cn=schema,cn=config"

##Step 5

We have to turn on the overlay for the database(s) to which we want it to apply. Create another dn as mentioned in ppolicy_overlay.ldif, by executing the below ldapadd command from its location and verify the entry being added:

ldapadd -Y EXTERNAL -H ldapi:/// -f ppolicy_overlay.ldif

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

adding new entry "olcOverlay=ppolicy,olcDatabase={2}hdb,cn=config"

The content of the ppolicy_overlay.ldif is provided below:

dn: olcOverlay=ppolicy,olcDatabase={2}hdb,cn=config
olcOverlay: ppolicy
objectClass: olcOverlayConfig
objectClass: olcPPolicyConfig
olcPPolicyDefault: cn=default,ou=pwpolicies,dc=example,dc=com
olcPPolicyHashCleartext: TRUE
olcPPolicyUseLockout: TRUE


##Step 6

When open LDAP is installed, some default access permissions are added to LDAP config database. We need to modify the access permissions so that application can perform WRITE operations on LDAP. For this purpose execute the below ldapadd command from permissions.ldif location and verify the entry being added:

ldapadd -Y EXTERNAL -H ldapi:/// -f permissions.ldif

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

modifying entry "olcDatabase={2}hdb,cn=config"

Example content of permissions.ldif is provided below:

dn: olcDatabase={2}hdb,cn=config
changetype: modify
replace: olcAccess
olcAccess: {0} to attrs=userPassword by self write by anonymous auth by dn.exact="cn=Manager,dc=example,dc=com" manage by dn.exact="cn=admin,cn=config" manage by dn.exact="cn=example,ou=example,dc=example,dc=com" write by * none
olcAccess: {1} to attrs=uid by self write by anonymous auth by dn.exact="cn=Manager,dc=example,dc=com" manage  by dn.exact="cn=admin,cn=config" manage by dn.exact="cn=example,ou=example,dc=example,dc=com" write by * none

##Step 7

Add password policies ldif file pwpolicies.ldif to the directory /etc/openldap executing the below command from the same directory:

ldapadd -x -D cn=Manager,dc=example,dc=com -w password -f pwpolicies.ldif

adding new entry "cn=default,ou=pwpolicies,dc=example,dc=com"

Example password policy is provided below:

       dn: ou=policies,dc=example,dc=com
       objectClass: organizationalUnit
       objectClass: top
       ou: policies

       dn: cn=default,ou=policies,dc=example,dc=com
       cn: default
       objectClass: pwdPolicy
       objectClass: person
       objectClass: top
       pwdAllowUserChange: TRUE
       pwdAttribute: userPassword
       pwdCheckQuality: 2
       pwdExpireWarning: 600
       pwdFailureCountInterval: 30
       pwdGraceAuthNLimit: 5
       pwdInHistory: 5
       pwdLockout: TRUE
       pwdLockoutDuration: 0
       pwdMaxAge: 0
       pwdMaxFailure: 5
       pwdMinAge: 0
       pwdMinLength: 5
       pwdMustChange: FALSE
       pwdSafeModify: FALSE
       sn: dummy value
