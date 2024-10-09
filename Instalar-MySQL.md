## 3. Iniciar sesión con wsgi y configurar MySQL

### 3.1 Iniciar sesión como `wsgi`
```bash
ssh wsgi@<tu-dirección-ip-pública>
```
### 3.2 Instalar MySQL
```bash
sudo apt update
sudo apt install mysql-server
```
### 3.3 Configurar MySQL
Asegurar la instalación de MySQL:
```bash
sudo mysql_secure_installation
```
* Responde las preguntas que aparecerán conforme a la configuración que desees.
Abre el cliente de MySQL como superusuario (sin contraseña):
```bash
sudo mysql
```
Cambia el método de autenticación de `auth_socket` a `mysql_native_password` y establece una contraseña para `root`:
```bash
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'tu_nueva_contraseña';
FLUSH PRIVILEGES;
exit;
```
* Reemplaza 'tu_nueva_contraseña' por la contraseña que desees usar para el usuario root.
### 3.4 Comprueba tu configuración
Finalmente, puedes reiniciar el servicio MySQL para asegurarte de que los cambios se apliquen correctamente:
```bash
sudo systemctl restart mysql
```
Probar el acceso con contraseña:
```bash
mysql -u root -p
```




