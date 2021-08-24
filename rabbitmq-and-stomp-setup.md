let's get the dokku plugin for rabbitmq
```
# on 0.19.x+
sudo dokku plugin:install https://github.com/dokku/dokku-rabbitmq.git rabbitmq
```
we need to use a custom docker image. the custom `Dockerfile` enables stomp and webstomp plugins.
use `docker build` to build the image then

```
dokku rabbitmq:create lolipop -i MyCustomImage -I myTag
```

```
# rabbitmqctl add_user "userforstomp"
Adding user "userforstomp" ...
Password:    
# rabbitmqctl list_vhosts --silent
# rabbitmqctl set_permissions -p "virtualhost-name-here" "userforstomp" "permissions_here"
Setting permissions for user "stomp" in vhost "virtualhost-name-here" ...
```