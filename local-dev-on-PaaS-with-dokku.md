# dokku prep

* install dokku on the host or use vagrant for local dev. 

>example for local dev.
1. install dokku with vagrant. make sure that port 8080 and port 22 are free on the host.
```
git clone https://github.com/dokku/dokku.git
vagrant up
```
2. point ssh to connect to the local running ssh service listening on port 22 which is forwarded to the dokku virtual machine ssh server listening on port 2222.

>either add in etc/hosts or create ~/.ssh/config file as below
```
Host dokku.me
    Port 22
```
3. get the private_key created during installation and add it to ssh-agent or use it directly when ssh to the machine
```
vagrant ssh-config dokku
```
>`IdentityFile` is the path to the automatically generated private key which is already installed on the dokku virtual machine under `~/.ssh/authorized_keys`. 
We can use the private key to connect to the host by either adding to the local ssh-agent (recommended) using `ssh-add /path/to/identity/file` or by providing the path to the private key with `ssh` command.
`User` is the user to use for ssh. The user name is `vagrant` in this case.

4. ssh to the host `ssh -i /path/to/identity/file/ vagrant@dokku.me` or if you added the `IdentityFile` to `ssh-agent` then just simply `ssh vagrant@dokku.me`. The same key is also automatically added to `dokku:ssh-keys` to enable ssh remote git push.

>verify ssh-keys are added to `dokku` using
```
dokku ssh-keys:list
```

5. enable global vhosts and domain. During installation domain is already configured to `dokku.me`. 
>Verify domain is configured
```
dokku domains:report --global
=====> Global domains information
       Domains global enabled:        true
       Domains global vhosts:         dokku.me
```
>if not `dokku domains:set-global dokku.me`

>virtualbox dokku machine configured a new host NAT network with IP `10.0.0.1/24`. `dokku.me` host IP is `10.0.0.2` along with all subdomains (i.e. yourapp.dokku.me). Verify by `ping dokku.me` from the host.
>more details https://github.com/dokku/dokku/blob/master/docs/getting-started/install/vagrant.md
