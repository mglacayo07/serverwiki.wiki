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