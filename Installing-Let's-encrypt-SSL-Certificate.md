## Introduction
Install letsencypt certificates in Webfaction is more difficult than an usual server, but we can use some interesting projects for help in this task. 

**This process only define the installation in a secure mode.**

## Based on
[https://gregbrown.co/code/letsencrypt-webfaction-automated](https://gregbrown.co/code/letsencrypt-webfaction-automated)

## Steps
1. Install acme.sh:
    ```
    curl https://get.acme.sh | sh 
    ```
2. Create .well-known folder in tmp.
    ```
    mkdir /home/USER/tmp/.well-known/
    ```
3. Create .well-known accessible by web. In the apache configuration file `/home/USER/webapps/APPNAME/apache2`, add this lines:
    ```
    LoadModule alias_module      modules/mod_alias.so
    Alias /.well-known/ /home/USER/tmp/.well-known/
    ```
4. Restart apache service
    ```
    /home/USER/webapps/APPNAME/apache2/bin/restart
    ```
5. Check that is working creating an example file
    ```
    echo "Hello World!" > /home/USER/tmp/.well-known/test.txt
    ```
    Check in browser http://www.sergioscorner.com/.well-known/test.txt
6. Create a certificate
    ```
    acme.sh --issue -w /home/USER/tmp/ -d www.sergioscorner.com
    ```
7. Download the new certificates and add its using Webfaction Control Panel. Follow [this instructions](https://docs.webfaction.com/user-guide/websites.html#add-a-certificate). You have to wait some minutes.

8. Create a redirect from HTTP to HTTPS. Follow [this instructions](https://docs.webfaction.com/software/static.html#static-redirecting-from-http-to-https). You have to wait some minutes again.