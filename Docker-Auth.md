https://github.com/docker/distribution/blob/master/docs/spec/auth/token.md

https://github.com/docker/distribution/blob/master/docs/spec/auth/jwt.md

https://github.com/itrp/docker-token-auth

https://github.com/cesanta/docker_auth

https://github.com/SUSE/Portus/blob/a0cea2af4227f86c447033f5052a7d5c85c44ebb/lib/portus/jwt_token.rb

http://connect2id.com/products/nimbus-jose-jwt/examples/jwt-with-rsa-signature



# Users
Users can be created-updated-deleted via administration UI
### List of users
![Users](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/users.png)
![user create](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-add.png)
![users show](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-show.png)
![user edit](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-modify.png)
![add user role](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-select-role.png)

# Roles

The security is role based. Spring security framework with ACL has been used. Every user has roles, role has list of permissions. 

Roles can be added and updated via administration UI
![roles](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/roles.png)
![add role](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-add.png)

Permission contain ip, repository and type:  pull, push, admin. Ip & repo checks by prefix of string
At result, user can has different permission types from roles. The highest will be used for repo

![role permissions](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-selecting-permission.png)

Roles can be added on edit user page




# Examples of roles

![role read all example](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-show-read-all.png)
![role push all example](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-show-push-hello.png)
![role jenkins example](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-jenkins.png)

