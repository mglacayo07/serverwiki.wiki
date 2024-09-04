# Ubuntu 24.04

Actualizamos el servidor
```
sudo apt-get update
sudo apt-get upgrade
```

Editamos el archivo 
```
sudo nano /etc/ssh/sshd_config
```

Modificamos las variables
```
PasswordAuthentication yes
KbdInteractiveAuthentication yes
```

Creamos el usuario y llenamos sus datos
```
sudo adduser wsgi
```

Le damos todos los permisos al usuario
```
sudo usermod -aG sudo wsgi
```


Reiniciamos ssh
```
sudo systemctl restart ssh
```


