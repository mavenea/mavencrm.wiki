now that dokku is up and running, we shall create the application and configure it

1. 
```
# create the app
dokku apps:create mavencrm

# clear any assigned domains
dokku domains:clear mavencrm

# enable vhosts support
dokku domains:add mavencrm dokku.me
dokku domains:enable mavencrm

```
2. create the mysql service and link it
```
# on 0.19.x+
sudo dokku plugin:install https://github.com/dokku/dokku-mysql.git mysql
dokku mysql:create mavencrm-db
# link mysql service
dokku mysql:link mavencrm-db mavencrm
```
3. specify buildpack to use ubuntu 20 base os instead of the default Ubuntu 18 base OS
```
dokku buildpacks:set-property mavencrm stack gliderlabs/herokuish:latest-20
```
4. deploy the app
```
# from your local machine mavencrm folder
# the remote username *must* be dokku or pushes will fail
cd mavencrm
git remote add dokku-remote dokku@dokku.me:mavencrm
# push to the remote branch
git push dokku-remote dev:master
-----> Cleaning up...
-----> Building mavencrm from gliderlabs/herokuish:latest-20
-----> Setting config vars
       CURL_CONNECT_TIMEOUT:  90
-----> Setting config vars
       CURL_TIMEOUT:  600
-----> Adding BUILD_ENV to build environment...
-----> PHP app detected
remote: -----> Bootstrapping...
remote: -----> Installing platform packages...
remote:        - php (7.4.22)
```
