# Alias python en terminal
Abrir el fichero `.bashrc` con gedit
```
gedit ~/.bashrc
```
Añadir al final del contenido las siguientes lineas
```
# habilitar alias para renombrar python3 a python
alias python=python3
```
Actualizar el fichero `.bashrc`
```
source ~/.bashrc
```
 
# Anaconda
Instalar los siguientes prerrequisitos
```
sudo apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxrandr2
sudo apt-get install libxss1 libxcursor1 libxcomposite1 libasound2 libxi6 libxtst6
```
Descargar el fichero .sh de la web [aqui](https://www.anaconda.com/download/success) y ejecutarlo con `bash`

```
bash Anaconda3-2023.07-1-Linux-x86_64.sh
```
Configurar anaconda para que el entorno base no se active al abrir una terminal nueva
```
conda config --set auto_activate_base false
```
## Anaconda-Navigator
Navigator viene incluído en Anaconda, para lanzarlo es necesario que algún entorno esté activado
```
conda activate base
```
Abrir el navegador de Anaconda
```
anaconda-navigator
```













# VSCODE
    Descargar el fichero .deb de la web [aqui](https://code.visualstudio.com/)
            

    
# ARDUINO
    Descargar el fichero .zip de la web y extraerlo
    Mover la carpeta y el icono a la ruta "/home/ramon/arduino"
    Crear lanzador para arduino
    $ sudo desktop-file-install arduino.desktop
    
# PYQT6 TOOLS
    Intalar en un entorno conda pyqt6
    $ pip install pyqt6-tools
    Crear lanzador para qtdesigner
    $ sudo desktop-file-install qtdesigner.desktop
    
# MYSQL
    Instalar el servicio del servidor mysql
    $ sudo apt install mysql-server
    $ sudo systemctl start mysql.service
    $ sudo systemctl enable mysql.service
    Asignar una contraseña a "root"
    $ sudo mysql
    mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
    Crear un nuevo usuario
    mysql> create user 'ramon-mysql'@'localhost' identified by 'ramon';
    mysql> grant all privileges on *.* to 'ramon-mysql'@'localhost' ;
    # MYSQL WORKBENCH
        Descargar el fichero .deb de la web
        echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
# MONGODB
    Instalar los siguientes prerequisitos
    $ sudo apt-get install gnupg curl
    $ sudo curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor
    $ echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
    $ sudo apt-get update
    $ sudo apt-get install mongodb-org
    $ sudo systemctl enable mongod
    $ sudo systemctl start mongod
    # MONGODB COMPASS
        Descargar el fichero .deb de la web
        
# DOCKER ENGINE
    Añadir la clave GPG de docker
    $ sudo apt-get update
    $ sudo apt-get install ca-certificates curl
    $ sudo install -m 0755 -d /etc/apt/keyrings
    $ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    $ sudo chmod a+r /etc/apt/keyrings/docker.asc
    Añadir el repositorio
    $ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    $ sudo apt-get update
    $ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    $ sudo docker run hello-world
    Dar permisos a docker para no necesitar sudo
    $ sudo cat /etc/passwd
    $ sudo groupadd docker
    $ sudo usermod -aG docker ramon
    $ docker run hello-world
    
# GIT
    $ sudo apt-get install git
    $ git config --global user.name xxxxx
    $ git config --global user.email ramon.rcl85@gmail.com
    
# POSTMAN
    Descargar el fichero .zip de la web y extraerlo
    Mover la carpeta a la ruta "/home/ramon/Postman"
    Crear lanzador para postman
    $ sudo desktop-file-install postman.desktop
    
# SSH (Secure Shell)
    Instalar el servidor SSH la máquina remota
    $ sudo apt-get install openssh-server
    Verificar que el servicio SSH está funcionando
    $ sudo systemctl status ssh
    Conectar a la máquina remota
    $ ssh usuario@direccion_ip
    $ ssh -p 2222 usuario@direccion_ip (si no es puerto por defecto)
    Permitir conexiones SSH por el firewall
    $ sudo ufw allow ssh
    $ sudo ufw allow 2222/tcp (si no es puerto por defecto)
    Desconectar de la máquina remota
    $ exit
    Conectar a la máquina remota por SFTP a través del explorador
