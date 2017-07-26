# Puikkari

These are the installation instructions for Puikkari on **Ubuntu Server 16.04**.

Tips:
- Use an SSH connection and tmux for easier installation.
- On Linux you can highlight the terminal commands one at a time and paste them by pressing the mouse wheel. (Doesn't override the clipboard.)

Note:
A fresh install of Ubuntu Server 16.04 should already have git and curl installed. If not, install them manually.

## Pre-installation

Edit /etc/apt/sources.list
```
sudo nano /etc/apt/sources.list
```

Add these two lines at the end of the file
```
deb http://downloads.skewed.de/apt/xenial xenial universe
deb-src http://downloads.skewed.de/apt/xenial xenial universe
```

Add docker repository
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable"
```

Update the system
```
sudo apt-get update && sudo apt-get upgrade -y
```

Install docker
```
sudo apt-get install -y docker-ce
```



## Environmental variables
Edit the ~/.profile file.
* Use whatever text editor you like.

```
nano ~/.profile
```

Add these lines at the end of the file.
```
export NODE_PATH="/usr/lib/nodejs:/usr/lib/node_modules:/usr/share/javascript"
export GOPATH=~/puikkari/topology-service/go
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
source ~/puikkari-settings.sh
```

Create Puikkari settings file
```
nano ~/puikkari-settings.sh
```

Add these lines to the file. Edit the values as needed.
```
# database settings
export DB_USER=postgres
export DB_PASSWORD=postgres
export DB_NAME=puikkari
export DB_HOST=127.0.0.1  
export DB_PORT=5432

# api settings
export PORT=8080
export API_URL=/api
export SECRET=puikkarisecret

# controller settings
export REDIS_HOST=127.0.0.1
export REDIS_PORT=6379
export LOG_LEVEL="error" # options (debug/info/warning/error/critical)
export PUIKKARI_ENABLED=True # (True/False) If enabled, the controller tries to report the topology to Puikkari
export PUIKKARI_HOST=http://127.0.0.1
export PUIKKARI_PORT=8080
export PUIKKARI_USER=admin
export PUIKKARI_PASSWORD=admin
export PUIKKARI_TOKEN=""
```

Doing this makes the environmental variables permanent for the current user.

Source .profile to add the variables to the current session or switch to a new terminal.
```
source ~/.profile
echo $GOPATH
```

You should see that the GOPATH variable is printed.

## Topology Service

Install postgresql
```
sudo apt-get install -y postgresql
```

Set postgresql password
```
sudo -u postgres psql -c "ALTER USER postgres with password 'postgres';"
```

Install Go language
```
wget https://storage.googleapis.com/golang/go1.7.4.linux-amd64.tar.gz -P /tmp
sudo tar -xzf /tmp/go1.7.4.linux-amd64.tar.gz -C /usr/local
```

Clone the topology-service repository
```
git clone https://cybertrust.labranet.jamk.fi/ct/puikkari-topology-service.git $GOPATH/src/topology-service
```

Install govendor
```
go get -u github.com/kardianos/govendor
```

Install topology service
```
cd $GOPATH/src/topology-service
govendor sync +external
go install ./...
```

Create the database
```
cd $GOPATH/src/topology-service/sql-tool
sql-tool create --file topo_service.sql
```

Create the admin user.

```
sql-tool adduser --username $PUIKKARI_USER --password $PUIKKARI_PASSWORD
```

Start the service
* **&** starts the topology service as a background process. Just press enter again after running the command. Alternatively use tmux and/or change to a new terminal.

```
topology-service --allow-origin=http://127.0.0.1:8080 --enablemq &
```

## Browser Client

Install required packages
```
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y build-essential nginx nodejs
```

Clone the browser-client repository
```
git clone https://cybertrust.labranet.jamk.fi/ct/puikkari-browser-client.git ~/puikkari/browser-client
```

Install dependencies and build
```
cd ~/puikkari/browser-client
npm install
node_modules/.bin/gulp
```

Remove the default nginx website entry
```
sudo rm /etc/nginx/sites-enabled/default
```

Create the Puikkari website entry
```
sudo nano /etc/nginx/sites-enabled/puikkari
```

Add the following lines to the file
* Modify the root path to match your user (USERNAME)

```
server {
        listen 80 default_server;

        root /home/USERNAME/puikkari/browser-client;
        index index.html;

        server_name localhost;

        location / {
                try_files $uri /index.html =404;
        }

        location /api {
                proxy_pass http://127.0.0.1:8080;
                rewrite ^/api/?(.*) /$1 break;
        }

        location /socket {
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $host;
                proxy_http_version 1.1;
                proxy_pass http://127.0.0.1:5000;
        }
}
```

Restart nginx to apply the changes
```
sudo service nginx restart
```

Open a web browser and navigate to the IP address of the server to check that the browser client is up and running.

## RabbitMQ

Pull docker container
```
sudo docker pull rabbitmq
```

Run container with
```
sudo docker run --name rabbitmq -p 5672:5672 rabbitmq &
```
Use "--name rabbitmq" in the command only when starting the container for the first time. 

Stop container with
```
sudo docker stop rabbitmq
```

## Redis

Pull docker container
```
sudo docker pull redis
```

Run container with
```
sudo docker run --name redis -p 6379:6379 redis &
```

Use "--name redis" in the command only when starting the container for the first time.

Stop container with
```
sudo docker stop redis
```

## Socket Service

Clone the socket-service repository
```
git clone https://cybertrust.labranet.jamk.fi/ct/puikkari-socket-service.git ~/puikkari/socket-service
```

Build
```
cd ~/puikkari/socket-service
npm install
```

Run
```
nodejs socket-service.js &
```

## SDN Controller

Install packages
```
sudo apt-get install -y --allow-unauthenticated python-graph-tool python-pip
```

Clone the sdn-controller repository
```
git clone https://cybertrust.labranet.jamk.fi/ct/puikkari-sdn-controller.git ~/puikkari/sdn-controller
```

Build
```
cd ~/puikkari/sdn-controller
pip install -r requirements.txt
```

If you get a locale error, try running this first
```
export LC_ALL=C
```

**TEMP**: Get & run
```
python3 get_token.py
source puikkari-settings.sh
```

Start the controller
```
ryu-manager ~/puikkari/sdn-controller/controller/main.py ~/puikkari/sdn-controller/controller/mq_listener/mq.py
```
## All done!
Open up a web browser and navigate to the IP address of the controller (or 127.0.0.1 locally). Login using the admin credentials.