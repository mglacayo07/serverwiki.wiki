Setup Server

Tested in ubuntu 24.04

Login to your ubuntu user using ssh credentials Update Server
```
sudo apt-get update
sudo apt-get upgrade
```

Allow to login with password:
```
sudo nano /etc/ssh/sshd_config
```
Set password auth to yes
```
PasswordAuthentication yes
```
Restart service
```
sudo service ssh restart
sudo systemctl restart ssh
```
Create a wsgi user
```
sudo adduser wsgi
sudo usermod -aG sudo wsgi
```

