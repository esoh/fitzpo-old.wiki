Note: this page is in need of heavy reconstruction

Create a EC2 container with new security group (webapp): HTTP/HTTPS security options from anywhere (SSH only from home internet)

Install node
install mysql-client

Create directories:
/var/www

Install git
Git clone your app in /var/www

My project looks like this:
/var/www/fitzpo/frontend/react-src
/var/www/fitzpo/backend

npm i to install packages

chmod directories:
find /var/www/myapp -type d -exec sudo chmod 755 {} \;
chmod files:
find /var/www/myapp -type f -exec sudo chmod 664 {} \;


## Deploying RDS
Security option: Create new security group, allow incoming connections from webapp security group, do not make public

Accessing RDS: find endpoint on aws console 
In the ec2 ssh client:
> mysql -h <endpointHere> -P 3306 -u <usernameHere> -p


## connect to database

Set up environmental variables in .env file in /var/www/myapp/backend
```
PROD_DB_USERNAME=''
PROD_DB_PASSWORD=''
PROD_DB_DATABASE=''
PROD_DB_HOST=''
PROD_DB_PORT=3306
PROD_DB_DIALECT='mysql'
PROD_APP_PORT=8080
PROD_AUTH_SECRET='define your own secret'
```

npm i -g sequelize-cli to set up the databases
sequelize db:create db:migrate for both NODE_ENV=development and NODE_ENV=production

## run app

Pm2 to handle running the services
npm i -g pm2

create/ensure pm2 config file /var/www/myapp/myapp.config.js
http://pm2.keymetrics.io/docs/usage/application-declaration/


pm2 start myapp.config.js --env production




## nginx
install nginx

Create and edit /etc/nginx/conf.d/myapp.conf with proxy pass

example:
```
server {
	server_name  myapp.com www.myapp.com;
	root /var/www/myapp/root/frontend/react-src/build;

	location / {
		try_files $uri /index.html;
	}

	location ^~ /api/ {
		proxy_pass http://privateIpHere:port/;
	}

	error_page   500 502 503 504  /50x.html;
	location = /50x.html {
 		root   /usr/share/nginx/html;
	}
}
```

then look up and install certbot to enable https. Have certbot automatically edit the config. 

then run these to start nginx.
```
sudo service nginx start
```

To reload nginx:
```
sudo nginx -s reload
```
To reload the server:
```
sudo pm2 startOrRestart /var/www/myapp/myapp.config.js --env production
