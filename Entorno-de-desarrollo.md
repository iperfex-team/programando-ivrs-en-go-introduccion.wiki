## Máquina virtual

Para implementar nuestro entorno de desarrollo vamos a necesitar un sistema de virtualización.  

Usaremos **Virtualbox v6.1** que es Multiplataforma y es OpenSource. 

Los requisitos de la configuración de las dos máquina virtuales son: 
 
 * **2 CPU**
 * **4 GB RAM** 
 * **20 GB Disco duro virtual** 
 * **1 PLACA modo Bridge** 


**Aclaración**: El alumno puede usar cualquier otro sistema de virtualización que desee sin afectar al curso. Correrá por su cuenta la configuración para armar su entorno de desarrollo. Tiene que contemplar que dicha máquina virtual esté configurada en modo bridge para poder asignar una IP de su misma subnet y poder trabajar de forma remota. 

**VirtualBox** - [Descarga](https://www.virtualbox.org/wiki/Downloads)

**Debian** - [Descarga](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-11.2.0-amd64-netinst.iso)

## Configuración VirtualBox Debian
 
Lo primero que debemos hacer es abrir VirtualBox y darle al botón **_Nueva_**. De esta forma comenzaremos el asistente de creación de la máquina virtual.

**Nota: Puede que tenga alguna diferencia de visualización en las pantallas de esta guía, esto dependerá de su sistema operativo.**

**Por favor instale el S.O tal cual se le indica en el video siguiente. (Haga click en la imagen)**

[![ScreenShot](https://i.vimeocdn.com/video/1079334951-728df895060d2409cbfe99e8f650bbbc09563355f7ecaaf459594af9056beefe-d?mw=960&mh=540)](https://vimeo.com/501980495/b704afb6e8)


### Instalación Paquetes

Nos conectamos al servidor utilizando algún cliente SSH e instalamos los siguientes paquetes.

Lista de paquetes a instalar:

* vim
* curl
* screen
* mc
* git
* unzip
* net-tools
* links2
* sudo
* ncdu **(ncdu /var/lib/docker)**
* nmap
* make
* mycli
* docker
* docker-compose

Ejecutamos los siguientes comandos.

```bash
su
apt update
apt -y install vim curl screen mc git unzip net-tools links2 sudo nmap make mycli
```

### Nuevo cliente GitHub

```bash
apt install -y gnupg2 software-properties-common dirmngr apt-transport-https lsb-release ca-certificates
apt-key adv --keyserver keyserver.ubuntu.com --recv-key C99B11DEB97541F0
apt-add-repository https://cli.github.com/packages
apt update
apt install -y gh
gh auth login ## primero tiene que ejecutar **gh auth login** y autenticarse
```

### Acceso ssh con root (por default esta desactivado)

```bash
sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
/etc/init.d/ssh restart
```


## Instalando Docker
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
docker info
```

## Customización docker

```bash
cat > /etc/docker/daemon.json <<ENDLINE
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m"
  }
}
ENDLINE
```

## Instalado docker-compose

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.3/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Personalizando el Prompt

```bash 
> /root/.bashrc && vim /root/.bashrc
````

Pegamos lo siguiente:

```bash
# ~/.bashrc: executed by bash(1) for non-login shells.

# Note: PS1 and umask are already set in /etc/profile. You should not
# need this unless you want different defaults for root.
PS1='\[\033[1;36m\]\u\[\033[1;31m\]@\[\033[1;32m\]\h:\[\033[1;35m\]\w\[\033[1;31m\]\$\[\033[0m\] '
# PS1='${debian_chroot:+($debian_chroot)}\h:\w\$ '
# umask 022

# You may uncomment the following lines if you want `ls' to be colorized:
export LS_OPTIONS='--color=auto'
eval "`dircolors`"
alias ls='ls $LS_OPTIONS'
alias ll='ls $LS_OPTIONS -l'
alias l='ls $LS_OPTIONS -lA'

#
# Some more alias to avoid making mistakes:
# alias rm='rm -i'
# alias cp='cp -i'
# alias mv='mv -i'

export HISTTIMEFORMAT="%d/%m/%y %T "

export LC_CTYPE=C
export LC_MESSAGES=C
export LC_ALL=C
export PATH=$PATH:/usr/local/sbin:/usr/sbin:/sbin
```
### Recargamos el /root/.bashrc

```bash
source /root/.bashrc
```
### Clone repositorio GitHub

```bash
cd /root
gh repo clone iperfex-team/programando-ivrs-en-go-introduccion
```

### Preparación de contenedores Docker

**Asterisk**

```bash
cd /root/programando-ivrs-en-go-introduccion/docker/build/asterisk-iax2
make
```

**FastAGI:**
```bash
cd /root/programando-ivrs-en-go-introduccion/docker/build/fastagi
make dev
```
**Docker Run:**
```bash
cd /root/programando-ivrs-en-go-introduccion/docker
docker-compose up -d
```


## Visual Studio Code 

Vamos a necesitar tres extensiones:

* [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)
* [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
* [Dracula Official](https://marketplace.visualstudio.com/items?itemName=dracula-theme.theme-dracula) - Opcional

### Remote - SSH

Verificamos la **interface ens33** con el comando ifconfig. En mi caso es 172.16.0.70

![ifconfig.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/ifconfig.png)

Volvemos al Visual Studio Code, utilizaremos **_Plugin Remote-SSH_** para conectarnos al entorno de desarrollo y poder realizar nuestro primer deploy. 

Hacemos click en la parte inferior izquierda como se muestra en la imagen y luego se nos abrirá otro menú. 

Luego click en **_Remote-SSH: Connect to Host..._**

![vsc-remote-ssh.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/vsc-remote-ssh.png)

Agregamos un nuevo SSH Host, para agendar el entorno de desarrollo.​

![vsc-remote-ssh2.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/vsc-remote-ssh2.png)

Colocamos el comando ssh root@ip_de_la_maquina_virtual​ (la cual lo obtuvimos con el comando ifconfig)

![vsc-remote-ssh3.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/vsc-remote-ssh3.png)

Seleccionemos nuestro *path home*

![vsc-remote-ssh4.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/vsc-remote-ssh4.png)

Se nos pedirá la contraseña de la máquina vitual.​ La contraseña es: **_curso_**

![vsc-remote-ssh5.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/vsc-remote-ssh5.png)

Se nos solicitará abrir el directorio remoto. ​Seguimos los 4 pasos.​

1. Explorer
2. Open Folder
3. Open File Or Folder​ **"/root"** 
4. OK

![vsc-remote-ssh6.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/vsc-remote-ssh6.png)



## Zoiper client

Vamos a utilizar **Zoiper v5** y configuramos la extension 100 usando Protocolo IAX2

Download: **https://www.zoiper.com/en/voip-softphone/download/current**

user: 100

pass: 12345

port: 4569

[![Zoiper01](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper01.png)

Ingresamos la IP del Asterisk (la IP del Debian que instalamos)

[![Zoiper02](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper02.png)

Luego click en **Skip**

[![Zoiper03](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper03.png)

Zoiper detecta automáticamente la configuración en este caso IAX UDP y click **Next**

[![Zoiper04](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper04.png)

Nos muestra la cuenta que hemos creado.

[![Zoiper05](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper05.png)

En el teclado marcamos *43 para realizar la prueba de eco.

[![Zoiper06](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper06.png)

Al realizar la prueba de eco podemos probar como se escucha, si tenemos delay, el audio en ambos sentidos, etc.

[![Zoiper07](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/zoiper07.png)