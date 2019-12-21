#! /bin/bash

sudo service httpd stop

sudo rm -rf /opt/backup/WebSite-Test

cd /opt/backup 

sudo git clone -b master https://github.com/learn-cloud/WebSite-Test.git

sudo rm -rf /var/www/html/*

sudo cp -pr /opt/backup/WebSite-Test/* /var/www/html/

sudo service httpd start#! /bin/bash

sudo service httpd stop

sudo rm -rf /opt/backup/WebSite-Test

cd /opt/backup 

sudo git clone -b master https://github.com/learn-cloud/WebSite-Test.git

sudo rm -rf /var/www/html/*

sudo cp -pr /opt/backup/WebSite-Test/* /var/www/html/

sudo service httpd start