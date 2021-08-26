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
>permissions should be restricted to the vhost and least permissions required.

## setting up nginx.conf.sigil
using a variable such as `RABBITMQ_WS_IP` with the command to retrieve the internal ip
this is used as the `proxy_pass` url for the `/stomp` location.
this way the ip address is obtained dynamically.
another solution would be using a block such as
```
set_by_lua_block $rabbitmq_ip { return os.execute("dokku rabbitmq:info rabbitmq --internal-ip") }
```
this [block](https://github.com/openresty/lua-nginx-module#set_by_lua_block) added under the `/stomp` location will retrieve the ip address and store it in the var, then we can use the var as `proxy_pass` url.

the other option which is used in our confiruation is using a dokku env variable

```
# set the var RABBITMQ_WS_IP
dokku config:set mavencrm RABBITMQ_WS_IP=$(dokku rabbitmq:info rabbitmq --internal-ip)
# nginx.conf.sigil will then use the variable
{{ var "RABBITMQ_WS_IP" }}
