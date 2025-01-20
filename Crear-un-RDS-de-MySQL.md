## 3. Crear un RDS de MySQL

### 3.1 Crear una instancia RDS
1. Inicia sesión en AWS.
2. Navega a RDS y selecciona "Crear base de datos".
3. Selecciona la creación sencilla de la base de datos.
4. Elige MySQL como motor de la base.
5. Modifica el nombre del identificador y usuario maestro de la base de datos.
6. Conecta la instancia de EC2 con la cuál estará relacionado.
7. Seleccione la auto administración de la contraseña.
8. Crea la base de datos.

### 3.2 Configura en la instancia EC2 la conexión
1. Conectate al servidor de la instancia
2. Instala mysql 
```
sudo apt install mysql-client-core-8.0
```
3. Conectate a la instancia de la base de datos
```mysql
mysql -h XXXX.xxxx.rds.amazonaws.com -u root -p
```

### 3.3 Configura tu variable de ambiente para tu host
1. Conectate al servidor
2. Abre el archivo `.bashrc` (si usas Bash) o `.bash_profile` (dependiendo de tu distribución Linux) en tu editor de texto favorito, por ejemplo:
```
nano ~/.bashrc
```
3. Agrega la siguiente línea al final del archivo:
```
export db=mydbinstance.cxj8xqvbe3m5.us-west-2.rds.amazonaws.com
```
4. Para que los cambios surtan efecto, ejecuta:
```
source ~/.bashrc
```
O, si modificaste .bash_profile, usa:
```
source ~/.bash_profile
```
