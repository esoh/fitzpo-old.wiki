Note: this page is in need of heavy reconstruction

Create a EC2 container with new security group (webapp): HTTP/HTTPS security options from anywhere (SSH only from home internet)

Install nvm then install node using nvm
https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

yum install git

Install nginx
sudo amazon-linux-extras install nginx1.12

Create directories:
/var/www

Git clone your app in /var/www

My project looks like this:
/var/www/fitzpo/frontend/react-src
/var/www/fitzpo/backend

Pm2 to handle running the services
Npm i -g pm2

create/ensure pm2 config file /var/www/myapp/myapp.config.js
http://pm2.keymetrics.io/docs/usage/application-declaration/

Need to install development tools (e.g. compiler like g++)
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compile-software.html

Allow npm i to create files and stuff
find /var/www/myapp -type d -exec sudo chmod 777 {} \;

Install dependencies
Npm i where necessary

Install mysql (MariaDB)
Yum install mariadb-server



Deploying RDS
Security option: Create new security group, allow incoming connections from webapp security group, do not make public

Accessing RDS: find endpoint on aws console 
In the ec2 ssh client:
> mysql -h <endpointHere> -P 3306 -u <usernameHere> -p

For me personally:
Set up environmental variables in .env file in /var/www/fitzpo/backend
Sequelize db:create
Sequelize db:migrate
For both NODE_ENV= production and development

Reset permissions
find /var/www/myapp/server -type d -exec sudo chmod 775 {} \;


Create and edit /etc/nginx/conf.d/myapp.conf with proxy pass

Reload nginx with > sudo nginx -s reload


