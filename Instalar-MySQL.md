## 3. Iniciar sesión con wsgi y configurar MySQL

### 3.1 Iniciar sesión como `wsgi`
```bash
ssh wsgi@<tu-dirección-ip-pública>
```
### 3.2 Instalar MySQL
```bash
sudo apt update
sudo apt install mysql-server
sudo systemctl start mysql
sudo systemctl enable mysql
```
### 3.3 Configurar MySQL
Asegurar la instalación de MySQL:
```bash
sudo mysql_secure_installation
```
Crear base de datos y usuario para Django:
```bash
sudo mysql -u root -p
```
Dentro del shell de MySQL, ejecutar:
```bash
CREATE DATABASE mi_proyecto_django;
CREATE USER 'django_user'@'localhost' IDENTIFIED BY 'contraseña_segura';
GRANT ALL PRIVILEGES ON mi_proyecto_django.* TO 'django_user'@'localhost';
FLUSH PRIVILEGES;
exit;
```
