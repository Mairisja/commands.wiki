AD log in and request information for any user: 

ldapsearch -h "ad server address" -D "user@mail.com" -W -b 'dc=lva,dc="domain name",dc=com' '(cn="LDAP name")'

_Get s list o_f AD servers:
host -t srv _ldap._"LDAP address"