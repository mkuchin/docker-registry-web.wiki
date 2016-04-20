https://github.com/docker/distribution/blob/master/docs/spec/auth/token.md

https://github.com/docker/distribution/blob/master/docs/spec/auth/jwt.md

https://github.com/itrp/docker-token-auth

https://github.com/cesanta/docker_auth

https://github.com/SUSE/Portus/blob/a0cea2af4227f86c447033f5052a7d5c85c44ebb/lib/portus/jwt_token.rb

http://connect2id.com/products/nimbus-jose-jwt/examples/jwt-with-rsa-signature

todo

User has roles

Roles has acl

acl - permission for ip, name and repository

persmissions -- pull, push, admin

ip & repo checks by start of string

For many permissions the highest will be used for repo
![roles](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/roles.png)
![add role](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-add.png)
![role permissions](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-selecting-permission.png)



![Users](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/users.png)
![user create](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-add.png)
![users show](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-show.png)
![user edit](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-modify.png)
![add user role](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/user-add.png)

![role read all example](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-show-read-all.png)
![role push all example](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-show-push-hello.png)
![role jenkins example](https://github.com/mkuchin/docker-registry-web/blob/auth/docs/images/role-jenkins.png)

