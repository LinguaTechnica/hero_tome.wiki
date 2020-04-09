# Deployment for Flask Using AWS Lightsail

Follow the steps below and use the Troubleshooting section if you run into errors. 

Windows users, see the troubleshooting section at the bottom of this file!


## Part I: Server Setup

Create a new instance of Ubuntu 18 on Lightsail. You'll be able to create a script to set it up. Copy and paste this:

```bash
hostnamectl set-hostname aws
apt-get update -y
apt-get upgrade -y
apt-get install -y postgresql python3.6 python3-pip python3-venv
sudo -u postgres createuser -s ubuntu
echo export VIRTUALENV_PYTHON=/usr/bin/python3.6 > /etc/profile.d/virtualenv_python.sh
```
> NOTE: `/etc/hosts` should have as its first line `127.0.0.1 localhost aws` and should already be setup. 

__2: AWS Key and IP__
Next, download your SSH key from your Accounts menu. Copy it to the `.ssh/` directory. Then set the permissions on it: `chmod 500 .ssh/aws.pem`

Go to the Lightsail dashboard and click on the instance of your server. Copy the IP address. Then create an ssh config file: `~/.ssh/config`. Add the following:

__3: SSH Config__
Windows users should skip this step because you may not have the option to do this.

```
Host awshb
    HostName PASTE THE IP ADDRESS HERE
    User ubuntu
    IdentityFile ~/.ssh/aws.pem
    IdentitiesOnly=yes
```
__4: Login__
Finally, you can login to your new server: 

```
# Using the SSH config ...
ssh awshb

# Without the config
ssh -i ~/.ssh/aws.pem ubuntu@IP_ADDRESS_OF_AWS_SERVER
```

You'll see a new prompt with `ubuntu@aws$`, which confirms you're on the server command prompt. Test that the setup script was successful by checking the env variable you created earlier: `echo $VIRTUALENV_PYTHON`

Check everything out and make sure it's installed with the following commands:
```bash
python3 --version
psql postgres
virtualenv
```

If they aren't installed, do it manually for each one you need. For example, if Python and Postgresql didn't install, I'd rerun the following commands:

```bash

sudo apt install postgresql python3-venv python3-pip
sudo -u postgres createuser -s ubuntu
```

## Part II: App Setup

First, login to your server. Then set up your app like you usually would on any other computer:

1. Clone
2. Setup environment
3. Install dependencies
4. Create database
5. Seed the database with data.

__2: Copy Environment Variables__

If you have credentials or other sensitive data that your app requires to work, your options are:
- Use a `secrets.sh` that you can copy to the server.
- Place the variables into the environment of your AWS instance.

If you have `secrets.sh`, use `scp` to copy it to the server: 

```
# Using SSH config
scp mylaptop/projects/secrets.sh awshb:project/path/

# Without SSH config
scp mylaptop/projects/secrets.sh ubuntu@AWS_IP_ADDRESS:path/to/project
```
> *Note that this command uses the SSH config name, 'awshb'!*
 
To use the AWS instance environment, login to the server and open the `.bashrc` file. The same variables that you have in `secrets.sh` can be placed inside this file. 

Either of these approaches is fine, they do the same thing.


__3: Nginx__

Install nginx: `sudo apt install -y nginx`. Once that's done visit the IP address for your server and see a welcome message. It's working!

Finally, let's configure the proxy server. Create a new file:
`sudo nano /etc/nginx/sites-enabled/myapp.conf` and paste the following:

```
server {
  listen 80 default_server;
  location / { proxy_pass http://127.0.0.1:5000; }
}
```

Reload the server: `sudo service nginx reload` and go to your browser. You should be live!


## Part III: Production Configuration

We're going to create a service that automatically manages our app to keep it running. First, disable debug mode on the app in your server.py

Then, create a new file:

`sudo nano /etc/systemd/system/myapp.service`

...and paste the following (feel free to modify it to suit your app):

```
[Unit]
Description=My App
After=network.target

[Service]
User=ubuntu
Group=ubuntu
Environment="LANG=en_US.UTF-8"
Environment="LANGUAGE=en_US.UTF-8:"
WorkingDirectory=/home/ubuntu/catapp/
ExecStart=/bin/bash -c "source secrets.sh\
&& source env/bin/activate\
&& python3 server.py &>> flask.log"
Restart=always

[Install]
WantedBy=multi-user.target
```

...and finally, turn the service on: 

```
sudo service myapp enable
sudo service myapp start
```

SUCCESS!

# Troubleshooting

Try these tips if you encounter any of these scenarios.

### Error: `Too many authentication failures`

Make sure you've used the SSH config provided above. Having multiple ssh keys in the `.ssh/` directory means the ssh client will try to connect using any of them until the login is successful. Using the config file will stop it from doing this.


### Error: `Permissions 0750 for '.../.ssh/aws.pem' are too open.`

You haven't correctly set the permissions on the key file. Run `chmod 500 .ssh/aws.pem` and try logging in again.


### Error: ` E: Could not get lock /var/lib/dpkg/lock - open (11: Resource temporarily unavailable)`

You'll see this error if you try to install or update new packages. Try the following:

```bash
# Get the PID
sudo lsof /var/lib/dpkg/lock

# Check to see if that process is active
ps cax | grep PID 

# If it's active, do the following:
sudo kill -9 PID  
sudo rm /var/lib/dpkg/lock
sudo rm /var/lib/dpkg/lock-frontend  # ONLY needed if it exists
sudo dpkg --configure -a
```

### Windows Users

* To use SSH on windows, you may have to use [PuTTy](https://www.putty.org/). 

