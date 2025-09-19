## Steps to run openldap 
docker-compose up -d openldap
docker cp ./init-ldap.ldif openldap:/container/service/slapd/assets/config/bootstrap/ldif/custom/
docker restart openldap

## accessible on 
ldap://localhost:389


## Add user to LDAP
docker cp ./openldap-ldif/add-user.ldif openldap:/tmp/add-user.ldif
docker exec -it openldap ldapadd -x -D "cn=admin,dc=biat,dc=int" -w AdminPass123 
-f /tmp/add-user.ldif
