## Configurar el proyecto de Django con Nginx
1. Instalar dependencias para Django:
* Asegúrate de estar logueado como `wsgi`. Luego, instala las siguientes dependencias:
```bash
sudo apt install python3-pip python3-dev libmysqlclient-dev python3-venv
```
2. Configurar el proyecto Django:
* Clona tu repositorio de Django:
```bash
git clone <URL-de-tu-repo>
cd <nombre-del-repo>
```
* Crea y activa un entorno virtual:
```bash
python3 -m venv venv
source venv/bin/activate
```
* Instala las dependencias del proyecto:
```bash
pip install -r requirements.txt
```
* Configura el archivo de settings.py de Django para conectarse a la base de datos MySQL:
```bash
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'mi_proyecto_django',
        'USER': 'django_user',
        'PASSWORD': 'contraseña_segura',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```
* Aplica las migraciones de la base de datos:
```bash
python manage.py migrate
```
3. Instalar y configurar Gunicorn:
* Instala Gunicorn:
```bash
pip install gunicorn
```
* Ejecuta Gunicorn para probar:
```bash
gunicorn --workers 3 --bind 0.0.0.0:8000 mi_proyecto_django.wsgi:application
```
4. Configurar Nginx:
* Instala Nginx:
```bash
sudo apt install nginx
```
* Configura Nginx para servir tu aplicación:
```bash
sudo nano /etc/nginx/sites-available/mi_proyecto_django
```
* Añade la siguiente configuración:
```bash
server {
    listen 80;
    server_name <tu-dominio-o-ip>;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        alias /ruta/a/static/files/;
    }

    location /media/ {
        alias /ruta/a/media/files/;
    }
}
```
* Enlaza y activa el sitio:
```bash
sudo ln -s /etc/nginx/sites-available/mi_proyecto_django /etc/nginx/sites-enabled
sudo nginx -t
sudo systemctl restart nginx
```