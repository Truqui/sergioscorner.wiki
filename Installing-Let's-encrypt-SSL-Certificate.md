## Introduction
Install letsencypt certificates in Webfaction is more difficult than an usual server, but we can use some interesting projects for help in this task. 

**This process only define the installation in a secure mode.**

## Based on
[https://gregbrown.co/code/letsencrypt-webfaction-automated](https://gregbrown.co/code/letsencrypt-webfaction-automated)

[https://github.com/gregplaysguitar/acme-webfaction/blob/master/README.md](https://github.com/gregplaysguitar/acme-webfaction/blob/master/README.md)



## Steps
1. Install acme.sh:
    ```
    curl https://get.acme.sh | sh 
    ```
2. Download acme_webfaction.py, move to bin directory in user home folder, and make it executable.
    ```
    wget https://raw.githubusercontent.com/gregplaysguitar/acme-webfaction/master/acme_webfaction.py
    cp ./acme_webfaction.py ~/bin/
    chmod +x ~/bin/acme_webfaction.py
    ```
3. Create .well-known folder in tmp.
    ```
    mkdir /home/USER/tmp/.well-known/
    ```
4. Create .well-known accessible by web. In the apache configuration file `/home/USER/webapps/APPNAME/apache2`, add this lines:
    ```
    LoadModule alias_module      modules/mod_alias.so
    Alias /.well-known/ /home/USER/tmp/.well-known/
    ```
5. Restart apache service
    ```
    /home/USER/webapps/APPNAME/apache2/bin/restart
    ```
6. Check that is working creating an example file
    ```
    echo "Hello World!" > /home/USER/tmp/.well-known/test.txt
    ```
    Check in browser http://www.example.com/.well-known/test.txt
