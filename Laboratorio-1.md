
## Sobre Go / GoLang

![Gopher](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/gopher.png)

**Golang** es un lenguaje de programación de código abierto creado por Google. Su enfoque principal es la productividad, algo esencial para quien actúa con sistemas multiplataforma.

**Conocido como Go**, el lenguaje se diferencia de los demás por ser compilado y altamente escalable. Sus creadores lo definen como “simplista”; teniendo en cuenta que facilita la creación de softwares simples, confiables y eficientes.

**Golang, considerado por muchos como el lenguaje del futuro.**

### ¿Qué es Go y para qué sirve?

Go se trata de un lenguaje compilado relativamente joven, por lo cual algunos programadores, tanto principiantes como avanzados, pueden cuestionarse la importancia de invertir recursos y tiempo en estudiarlo. ¿Valdrá la pena hacerlo y, de ser así, cuál es el mejor punto de partida?

Hagamos nuestro primer código en **Go** y veamos su potencial :) https://go.dev/play

![Go Playground](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/go_playground.png)


## Asterisk AGI library for Go

Esta es una biblioteca de interfaz Asterisk AGI que se puede usar tanto para AGI clásico, con un ejecutable independiente, o FastAGI, con un servidor TCP.

[GitHub](https://github.com/CyCoreSystems/agi)

Estas son todas las funciones que tiene la librería:

* [Answer](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L296)
* [Command](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L212)
* [Close](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L196)
* [Exec](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L314)
* [Get](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L320)
* [GetData](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L325)
* [Hangup](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L334)
* [Record](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L360)
* [SayAlpha](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L398)
* [SayDate](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L416)
* [SayDateTime](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L425)
* [SayDigits](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L407)
* [SayNumber](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L443)
* [SayPhonetic](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L452)
* [SayTime](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L461)
* [Set](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L471)
* [SetLogger](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L505)
* [Status](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L301)
* [StreamFile](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L476)
* [Verbose](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L485)
* [Verbosef](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L490)
* [WaitForDigit](https://github.com/CyCoreSystems/agi/blob/37c07753e2eeb1fb85d10623bed5653939990742/agi.go#L495)

## Creando nuestro primer Ejemplo: **Hello World**

Desde nuestro **Visual Studio Code** nos conectamos a nuestro servidor de desarrollo utilizando la extensión **Remote - SSH**

### Ejemplo0

Llamar desde el Zoiper al interno 12345 para hacer nuestra primera prueba. 

Para eso vamos a crear el archivo **/root/programando-ivrs-en-go-introduccion/code/ejemplo0/ejemplo0.go** y vamos a realizar nuestro primer ejemplo utilizando la librería. 

1. Creamos el directorio 

```bash
mkdir -p /root/programando-ivrs-en-go-introduccion/code/ejemplo0
```


2. Creamos desde el **Visual Studio Code** el archivo.

```bash
code /root/programando-ivrs-en-go-introduccion/code/ejemplo0/ejemplo0.go
```

Pegamos este código y salvamos.

```
package main

import "github.com/CyCoreSystems/agi"

func main() {
   agi.Listen(":8000", handler)
}

func handler(a *agi.AGI) {
   defer a.Close()

   a.Answer()
   err := a.Set("MYVAR", "HelloWorld!")
   if err != nil {
      panic("failed to set variable MYVAR")
   }
   a.Hangup()
}
```

### Attach Shell (fastagi-dev)

Vamos a ejecutar el código fuente desde El contenedor de **Docker fastagi-dev** para ello, desde el menu izquierda hacemos click en el icono de Docker

Luego desde el listado de Contenedores en ejecución, hacemos click y seleccionamos **Attach Shell** como en la siguiente imagen.

![Docker Attach Shell fastagi-dev](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev.png)

Se tendría que crear una nueva terminal mostrando algo como esto.

![Terminal fastagi-dev](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev1.png)

Luego hacemos **ls -la** y veremos el directorio **ejemplo0**

![ejemplo0.png](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-ejemplo0.png)


### Inicializar Código

**go mod init**

Inicializamos nuestro primer proyecto como un módulo. Es como el npm init si has usado NPM antes.

Una vez que hayas hecho eso, se va a generar un archivo llamado go.mod que es el que se encarga de llevar un registro de las dependencias de tu proyecto. Para instalarlas, ejecuta:

```bash
cd ejemplo0
go mod init ejemplo0
```

La salida sería como esto.

![go mod init ejemplo0](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-mod-init-ejemplo0.png)

**go mod tidy**

Eso comenzará a instalar los módulos que dependen nuestro proyecto. Va a descubrir todo automáticamente, simplemente leyendo el archivos del código fuente **ejemplo01.go**. Y finalmente ya podrás ejecutar o compilar nuestro servicio.

```bash
go mod tidy
```
Ver imagen:

![go mod tidy](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-mod-tidy-ejemplo0.png)

**Resumen:**

Al iniciar el proyecto se nos crea un archivo llamado **go.mod** y al utilizar **go mod tidy** modifica el archivo **go.mod** con un registro de las Librerías requeridas y tambien crea un nuevo archivo llamado **go.sum** con registro de repositorio en github en este caso.

**go.mod**

![go.mod](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-mod-ejemplo0.png)

**go.sum**

![go.sum](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-sum-ejemplo0.png)


Tenemos 3 archivos en total.

```bash
bash-5.1# ls -la 
total 20
drwxr-xr-x    2 root     root          4096 Feb 21 13:18 .
drwxr-xr-x    3 root     root          4096 Feb 21 12:52 ..
-rw-r--r--    1 root     root           286 Feb 21 12:52 ejemplo0.go
-rw-r--r--    1 root     root           120 Feb 21 13:18 go.mod
-rw-r--r--    1 root     root           336 Feb 21 13:18 go.sum
```

**go run**

Ahora vamos a ejecutar por primera vez nuestro servicio. En este caso vamos a ejecutarlo sin compilar para hacer pruebas y al finalizar los ejemplos vamos a crear nuestro binario.

![go run ejemplo0](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-run-ejemplo0.png)

### Attach Shell (asterisk-iax2)

Por último vamos a ejecutar nuestro contenedor de **voip** como hicimos con el contenedor de **fastagi** de la misma forma.

![Docker Attach Shell asterisk-iax2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-ejemplo0.png)

Una vez dentro del contenedor **voip** ejecutaremos el comando

```bash
asterisk -rvvvvvvvvvvv
```

Y luego **agi set debug on** dentro de la terminal de Asterisk

```bash
agi set debug on
```

![asterisk -rvvvvvvvvvvv](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-ejemplo0-asterisk-agi-set-debug-on.png)


Realicemos una llamada desde el **Zoiper** a la extensión **12345** y analicemos la salida.

![Call 12345](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-ejemplo0-asterisk-call-12345.png)

Podemos ver que la llamadas en la prioridad 2 llama al agi://fastagi:8000 y luego le enviamos Comandos:

* ANSWER
* SET VARIABLE MYVAR HelloWorld!
* HANGUP

Y cada comando nos devuelve un TX 200

![Call 12345](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-ejemplo0-asterisk-call-12345-01.png)


### Ejemplo1

### AGI Commands

https://wiki.asterisk.org/wiki/display/AST/AGI+Commands

* [VERBOSE](https://wiki.asterisk.org/wiki/display/AST/AGICommand_verbose)
* [ANSWER](https://wiki.asterisk.org/wiki/display/AST/AGICommand_answer)
* [SET VARIABLE](https://wiki.asterisk.org/wiki/display/AST/AGICommand_set+variable)
* [STREAM FILE](https://wiki.asterisk.org/wiki/display/AST/AGICommand_stream+file)
* [HANGUP](https://wiki.asterisk.org/wiki/display/AST/AGICommand_hangup)


1. Creamos el directorio 

```bash
mkdir -p /root/programando-ivrs-en-go-introduccion/code/ejemplo1
```


2. Creamos desde el **Visual Studio Code** el archivo.

```bash
code /root/programando-ivrs-en-go-introduccion/code/ejemplo1/ejemplo1.go
```

Pegamos este código y salvamos.

```bash
package main

import (
	"log"
	"os"

	"github.com/CyCoreSystems/agi"
)

var portFastAGI string
var serverMediaURL string

func init(){

	portFastAGI = goDotEnvVariable("FASTAGI_PORT")
	if portFastAGI == "" {
		portFastAGI = "8000"
	}

	serverMediaURL = goDotEnvVariable("SERVER_MEDIA")
	if serverMediaURL == "" {
		serverMediaURL = "http://fastagi:8011/"
	}

}

func main() {

	log.Println("FastAGI Server agi://0.0.0.0:" + portFastAGI + " running...")
	agi.Listen(":"+portFastAGI, handler)

}

func handler(a *agi.AGI) {
	defer a.Close()

	a.Verbose(". .: DEMO :.", 1)
	a.Answer()
	a.Set("CHANNEL(language)", "es")
	a.Verbose("PRUEBA 4 - PLAYBACK AUDIO", 1)
	a.StreamFile("tt-monkeys", "#", 1)
	a.Set("__VAR_GLOBAL", a.Variables["agi_arg_1"])
	a.Hangup()

}
```

### Ejemplo2

Funciones que vamos a utilizar.

* [switch](https://gobyexample.com/switch) - https://go.dev/play/p/ZkIf9zExZXx
* a.Answer
* a.Verbose
* a.Set
* a.StreamFile
* a.Get
* a.Exec

1. Creamos el directorio 

```bash
mkdir -p /root/programando-ivrs-en-go-introduccion/code/ejemplo2
```


2. Creamos desde el **Visual Studio Code** el archivo.

```bash
code /root/programando-ivrs-en-go-introduccion/code/ejemplo2/ejemplo2.go
```

Pegamos este código y salvamos.


```bash
package main

import (
	"log"
	"os"

	"github.com/CyCoreSystems/agi"

)

/**
* Get env variables
**/
func goDotEnvVariable(key string) string {
	return os.Getenv(key)
}

var portFastAGI string
var serverMediaURL string

func main() {

	portFastAGI = goDotEnvVariable("FASTAGI_PORT")
	if portFastAGI == "" {
		portFastAGI = "8000"
	}

	serverMediaURL = goDotEnvVariable("SERVER_MEDIA")
	if serverMediaURL == "" {
		serverMediaURL = "http://fastagi:8011/"
	}

	log.Println("FastAGI Server agi://0.0.0.0:" + portFastAGI + " running...")
	agi.Listen(":"+portFastAGI, handler)

}

func handler(a *agi.AGI) {
	defer a.Close()

	a.Verbose(". .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :.", 1)
	action := a.Variables["agi_arg_1"]

	switch action {

	case "prueba1":

		a.Answer()
		a.Verbose("PRUEBA 1 - VERBOSE", 1)

	case "prueba2":

		a.Answer()
		a.Verbose("PRUEBA 2 - VERBOSE", 1)
		a.Set("__VAR_GLOBAL", "es")

	case "prueba3":

		a.Answer()
		a.Verbose("PRUEBA 3 - AGI VARIABLE", 1)
		a.Verbose("RETURN: ->"+a.Variables["agi_arg_1"]+"<-", 1)

	case "prueba4":

		a.Answer()
		a.Set("CHANNEL(language)", "es")
		a.Verbose("PRUEBA 4 - PLAYBACK AUDIO", 1)
		a.StreamFile("tt-monkeys", "#", 1)
		a.Set("__VAR_GLOBAL", a.Variables["agi_arg_1"])
		varGlobal, err := a.Get("VAR_GLOBAL")
		if err != nil {
			return
		}
		a.Verbose("RETURN: ->"+varGlobal+"<-", 1)
		a.Exec("DumpChan", "")

	default:

		a.Verbose("DEFAULT - VERBOSE", 1)

	}

	a.Hangup()
	//os.Exit(0)
}
```

Vamos a la terminar del contenedor **fastagi-dev** la cual ya tenemos abierta por el ejemplo0 [Docker Attach Shell fastagi-dev](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-fastagi-dev)

```bash
cd ejemplo2
go mod init ejemplo2
go mod tidy
go run ejemplo2
```

![go mod init ejemplo2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-run-ejemplo2.png)

Nos cambiamos de terminal al contenedor **asterisk-iax2** la cual ya tenemos abierta por el ejemplo0 [Docker Attach Shell asterisk-iax2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-asterisk-iax2)

Editamos el contexto para enviar al **FastAGI** distinto argumento, para ello vamos a editar el **extensions.conf** y modificaremos el contexto fastagi

```bash
vim +48 extensions.conf
```
![vim +48 extensions.conf](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-vim-48-extension-conf.png)

La idea es enviar uno por uno **prueba1** al **prueba4**

![Cambiar argumento](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-vim-extension-conf.png)

Dentro de la terminal presionamos la tecla **i** "para estar en modo edición INSERT", nos movemos con el cursor hasta la palabra ivrdemo1 que esta en Posición 41 y cambiamos por prueba1:

![prueba1](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-vim-48-extension-conf-prueba1.png)

Para salvar presionamos la tecla **esc** y luego :wq! "dos puntos + w + q + símbolo de exclamación"

Ejecutamos el comando **asterisk -rvvvvvvvvvvv** y recargamos el dialplan

```bash
asterisk -rvvvvvvvvvvv
```
```bash
voip*CLI> dialplan reload
```

Y luego **agi set debug on** dentro de la terminal de Asterisk

```bash
voip*CLI> agi set debug on
```

![dialplan reload](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-cli-dialplan-reload.png)


Realicemos una llamada desde el **Zoiper** a la extensión **12345** y analicemos la salida.

**Nota: este proceso debe repetirse 4 veces y tendrían que recargar el dialplan.**

**prueba1**
```bash
Asterisk 18.2.2, Copyright (C) 1999 - 2018, Digium, Inc. and others.
Created by Mark Spencer <markster@digium.com>
Asterisk comes with ABSOLUTELY NO WARRANTY; type 'core show warranty' for details.
This is free software, with components licensed under the GNU General Public
License version 2 and other licenses; you are welcome to redistribute it under
certain conditions. Type 'core show license' for details.
=========================================================================
Connected to Asterisk 18.2.2 currently running on voip (pid = 1)
    -- Accepting AUTHENTICATED call from 172.16.0.10:64281:
    --        > requested format = g723,
    --        > requested prefs = (),
    --        > actual format = ulaw,
    --        > host prefs = (ulaw|alaw|gsm),
    --        > priority = mine
    -- Executing [12345@from-internal:1] NoOp("IAX2/100-2427", "DOCKER ASTERISK FASTAGI GO") in new stack
    -- Executing [12345@from-internal:2] AGI("IAX2/100-2427", "agi://fastagi:8000,prueba1,es") in new stack
AGI Tx >> agi_network: yes
<IAX2/100-2427>AGI Tx >> agi_request: agi://fastagi:8000
<IAX2/100-2427>AGI Tx >> agi_channel: IAX2/100-2427
<IAX2/100-2427>AGI Tx >> agi_language: en
<IAX2/100-2427>AGI Tx >> agi_type: IAX2
<IAX2/100-2427>AGI Tx >> agi_uniqueid: 1645551698.11
<IAX2/100-2427>AGI Tx >> agi_version: 18.2.2
<IAX2/100-2427>AGI Tx >> agi_callerid: 100
<IAX2/100-2427>AGI Tx >> agi_calleridname: Test
<IAX2/100-2427>AGI Tx >> agi_callingpres: 1
<IAX2/100-2427>AGI Tx >> agi_callingani2: 0
<IAX2/100-2427>AGI Tx >> agi_callington: 0
<IAX2/100-2427>AGI Tx >> agi_callingtns: 0
<IAX2/100-2427>AGI Tx >> agi_dnid: 12345
<IAX2/100-2427>AGI Tx >> agi_rdnis: unknown
<IAX2/100-2427>AGI Tx >> agi_context: from-internal
<IAX2/100-2427>AGI Tx >> agi_extension: 12345
<IAX2/100-2427>AGI Tx >> agi_priority: 2
<IAX2/100-2427>AGI Tx >> agi_enhanced: 0.0
<IAX2/100-2427>AGI Tx >> agi_accountcode: 
<IAX2/100-2427>AGI Tx >> agi_threadid: 140473317776184
<IAX2/100-2427>AGI Tx >> agi_arg_1: prueba1
<IAX2/100-2427>AGI Tx >> agi_arg_2: es
<IAX2/100-2427>AGI Tx >> 
<IAX2/100-2427>AGI Rx << VERBOSE ". .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :." 1
 agi://fastagi:8000,prueba1,es: . .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :.
<IAX2/100-2427>AGI Tx >> 200 result=1
<IAX2/100-2427>AGI Rx << ANSWER
<IAX2/100-2427>AGI Tx >> 200 result=0
<IAX2/100-2427>AGI Rx << VERBOSE "PRUEBA 1 - VERBOSE" 1
 agi://fastagi:8000,prueba1,es: PRUEBA 1 - VERBOSE
<IAX2/100-2427>AGI Tx >> 200 result=1
<IAX2/100-2427>AGI Rx << HANGUP
<IAX2/100-2427>AGI Tx >> 200 result=1
<IAX2/100-2427>AGI Tx >> HANGUP
    -- <IAX2/100-2427>AGI Script agi://fastagi:8000 completed, returning 4
<IAX2/100-2427>AGI Tx >> HANGUP
  == Spawn extension (from-internal, 12345, 2) exited non-zero on 'IAX2/100-2427'
    -- Executing [h@from-internal:1] Hangup("IAX2/100-2427", "") in new stack
  == Spawn extension (from-internal, h, 1) exited non-zero on 'IAX2/100-2427'
    -- Hungup 'IAX2/100-2427'
voip*CLI> 
```

**prueba2**
```bash
bash-5.1# asterisk -rvvvvvvvvvvv
Asterisk 18.2.2, Copyright (C) 1999 - 2018, Digium, Inc. and others.
Created by Mark Spencer <markster@digium.com>
Asterisk comes with ABSOLUTELY NO WARRANTY; type 'core show warranty' for details.
This is free software, with components licensed under the GNU General Public
License version 2 and other licenses; you are welcome to redistribute it under
certain conditions. Type 'core show license' for details.
=========================================================================
Connected to Asterisk 18.2.2 currently running on voip (pid = 1)
    -- Accepting AUTHENTICATED call from 172.16.0.10:64281:
    --        > requested format = g723,
    --        > requested prefs = (),
    --        > actual format = ulaw,
    --        > host prefs = (ulaw|alaw|gsm),
    --        > priority = mine
    -- Executing [12345@from-internal:1] NoOp("IAX2/100-8127", "DOCKER ASTERISK FASTAGI GO") in new stack
    -- Executing [12345@from-internal:2] AGI("IAX2/100-8127", "agi://fastagi:8000,prueba2,es") in new stack
AGI Tx >> agi_network: yes
<IAX2/100-8127>AGI Tx >> agi_request: agi://fastagi:8000
<IAX2/100-8127>AGI Tx >> agi_channel: IAX2/100-8127
<IAX2/100-8127>AGI Tx >> agi_language: en
<IAX2/100-8127>AGI Tx >> agi_type: IAX2
<IAX2/100-8127>AGI Tx >> agi_uniqueid: 1645551833.13
<IAX2/100-8127>AGI Tx >> agi_version: 18.2.2
<IAX2/100-8127>AGI Tx >> agi_callerid: 100
<IAX2/100-8127>AGI Tx >> agi_calleridname: Test
<IAX2/100-8127>AGI Tx >> agi_callingpres: 1
<IAX2/100-8127>AGI Tx >> agi_callingani2: 0
<IAX2/100-8127>AGI Tx >> agi_callington: 0
<IAX2/100-8127>AGI Tx >> agi_callingtns: 0
<IAX2/100-8127>AGI Tx >> agi_dnid: 12345
<IAX2/100-8127>AGI Tx >> agi_rdnis: unknown
<IAX2/100-8127>AGI Tx >> agi_context: from-internal
<IAX2/100-8127>AGI Tx >> agi_extension: 12345
<IAX2/100-8127>AGI Tx >> agi_priority: 2
<IAX2/100-8127>AGI Tx >> agi_enhanced: 0.0
<IAX2/100-8127>AGI Tx >> agi_accountcode: 
<IAX2/100-8127>AGI Tx >> agi_threadid: 140473317776184
<IAX2/100-8127>AGI Tx >> agi_arg_1: prueba2
<IAX2/100-8127>AGI Tx >> agi_arg_2: es
<IAX2/100-8127>AGI Tx >> 
<IAX2/100-8127>AGI Rx << VERBOSE ". .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :." 1
 agi://fastagi:8000,prueba2,es: . .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :.
<IAX2/100-8127>AGI Tx >> 200 result=1
<IAX2/100-8127>AGI Rx << ANSWER
<IAX2/100-8127>AGI Tx >> 200 result=0
<IAX2/100-8127>AGI Rx << VERBOSE "PRUEBA 2 - VERBOSE" 1
 agi://fastagi:8000,prueba2,es: PRUEBA 2 - VERBOSE
<IAX2/100-8127>AGI Tx >> 200 result=1
<IAX2/100-8127>AGI Rx << SET VARIABLE __VAR_GLOBAL es
<IAX2/100-8127>AGI Tx >> 200 result=1
<IAX2/100-8127>AGI Rx << HANGUP
<IAX2/100-8127>AGI Tx >> 200 result=1
<IAX2/100-8127>AGI Tx >> HANGUP
    -- <IAX2/100-8127>AGI Script agi://fastagi:8000 completed, returning 4
<IAX2/100-8127>AGI Tx >> HANGUP
  == Spawn extension (from-internal, 12345, 2) exited non-zero on 'IAX2/100-8127'
    -- Executing [h@from-internal:1] Hangup("IAX2/100-8127", "") in new stack
  == Spawn extension (from-internal, h, 1) exited non-zero on 'IAX2/100-8127'
    -- Hungup 'IAX2/100-8127'
```

**prueba3**
```bash
bash-5.1# asterisk -rvvvvvvvvvvv
Asterisk 18.2.2, Copyright (C) 1999 - 2018, Digium, Inc. and others.
Created by Mark Spencer <markster@digium.com>
Asterisk comes with ABSOLUTELY NO WARRANTY; type 'core show warranty' for details.
This is free software, with components licensed under the GNU General Public
License version 2 and other licenses; you are welcome to redistribute it under
certain conditions. Type 'core show license' for details.
=========================================================================
Connected to Asterisk 18.2.2 currently running on voip (pid = 1)
    -- Accepting AUTHENTICATED call from 172.16.0.10:64281:
    --        > requested format = g723,
    --        > requested prefs = (),
    --        > actual format = ulaw,
    --        > host prefs = (ulaw|alaw|gsm),
    --        > priority = mine
    -- Executing [12345@from-internal:1] NoOp("IAX2/100-1663", "DOCKER ASTERISK FASTAGI GO") in new stack
    -- Executing [12345@from-internal:2] AGI("IAX2/100-1663", "agi://fastagi:8000,prueba3,es") in new stack
AGI Tx >> agi_network: yes
<IAX2/100-1663>AGI Tx >> agi_request: agi://fastagi:8000
<IAX2/100-1663>AGI Tx >> agi_channel: IAX2/100-1663
<IAX2/100-1663>AGI Tx >> agi_language: en
<IAX2/100-1663>AGI Tx >> agi_type: IAX2
<IAX2/100-1663>AGI Tx >> agi_uniqueid: 1645551915.15
<IAX2/100-1663>AGI Tx >> agi_version: 18.2.2
<IAX2/100-1663>AGI Tx >> agi_callerid: 100
<IAX2/100-1663>AGI Tx >> agi_calleridname: Test
<IAX2/100-1663>AGI Tx >> agi_callingpres: 1
<IAX2/100-1663>AGI Tx >> agi_callingani2: 0
<IAX2/100-1663>AGI Tx >> agi_callington: 0
<IAX2/100-1663>AGI Tx >> agi_callingtns: 0
<IAX2/100-1663>AGI Tx >> agi_dnid: 12345
<IAX2/100-1663>AGI Tx >> agi_rdnis: unknown
<IAX2/100-1663>AGI Tx >> agi_context: from-internal
<IAX2/100-1663>AGI Tx >> agi_extension: 12345
<IAX2/100-1663>AGI Tx >> agi_priority: 2
<IAX2/100-1663>AGI Tx >> agi_enhanced: 0.0
<IAX2/100-1663>AGI Tx >> agi_accountcode: 
<IAX2/100-1663>AGI Tx >> agi_threadid: 140473317776184
<IAX2/100-1663>AGI Tx >> agi_arg_1: prueba3
<IAX2/100-1663>AGI Tx >> agi_arg_2: es
<IAX2/100-1663>AGI Tx >> 
<IAX2/100-1663>AGI Rx << VERBOSE ". .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :." 1
 agi://fastagi:8000,prueba3,es: . .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :.
<IAX2/100-1663>AGI Tx >> 200 result=1
<IAX2/100-1663>AGI Rx << ANSWER
<IAX2/100-1663>AGI Tx >> 200 result=0
<IAX2/100-1663>AGI Rx << VERBOSE "PRUEBA 3 - AGI VARIABLE" 1
 agi://fastagi:8000,prueba3,es: PRUEBA 3 - AGI VARIABLE
<IAX2/100-1663>AGI Tx >> 200 result=1
<IAX2/100-1663>AGI Rx << VERBOSE "RETURN: ->prueba3<-" 1
 agi://fastagi:8000,prueba3,es: RETURN: ->prueba3<-
<IAX2/100-1663>AGI Tx >> 200 result=1
<IAX2/100-1663>AGI Rx << HANGUP
<IAX2/100-1663>AGI Tx >> 200 result=1
<IAX2/100-1663>AGI Tx >> HANGUP
    -- <IAX2/100-1663>AGI Script agi://fastagi:8000 completed, returning 4
<IAX2/100-1663>AGI Tx >> HANGUP
  == Spawn extension (from-internal, 12345, 2) exited non-zero on 'IAX2/100-1663'
    -- Executing [h@from-internal:1] Hangup("IAX2/100-1663", "") in new stack
  == Spawn extension (from-internal, h, 1) exited non-zero on 'IAX2/100-1663'
    -- Hungup 'IAX2/100-1663'
```

**prueba4**
```bash
bash-5.1# asterisk -rvvvvvvvvvvv
Asterisk 18.2.2, Copyright (C) 1999 - 2018, Digium, Inc. and others.
Created by Mark Spencer <markster@digium.com>
Asterisk comes with ABSOLUTELY NO WARRANTY; type 'core show warranty' for details.
This is free software, with components licensed under the GNU General Public
License version 2 and other licenses; you are welcome to redistribute it under
certain conditions. Type 'core show license' for details.
=========================================================================
Connected to Asterisk 18.2.2 currently running on voip (pid = 1)
    -- Accepting AUTHENTICATED call from 172.16.0.10:64281:
    --        > requested format = g723,
    --        > requested prefs = (),
    --        > actual format = ulaw,
    --        > host prefs = (ulaw|alaw|gsm),
    --        > priority = mine
    -- Executing [12345@from-internal:1] NoOp("IAX2/100-1881", "DOCKER ASTERISK FASTAGI GO") in new stack
    -- Executing [12345@from-internal:2] AGI("IAX2/100-1881", "agi://fastagi:8000,prueba4,es") in new stack
AGI Tx >> agi_network: yes
<IAX2/100-1881>AGI Tx >> agi_request: agi://fastagi:8000
<IAX2/100-1881>AGI Tx >> agi_channel: IAX2/100-1881
<IAX2/100-1881>AGI Tx >> agi_language: en
<IAX2/100-1881>AGI Tx >> agi_type: IAX2
<IAX2/100-1881>AGI Tx >> agi_uniqueid: 1645552001.17
<IAX2/100-1881>AGI Tx >> agi_version: 18.2.2
<IAX2/100-1881>AGI Tx >> agi_callerid: 100
<IAX2/100-1881>AGI Tx >> agi_calleridname: Test
<IAX2/100-1881>AGI Tx >> agi_callingpres: 1
<IAX2/100-1881>AGI Tx >> agi_callingani2: 0
<IAX2/100-1881>AGI Tx >> agi_callington: 0
<IAX2/100-1881>AGI Tx >> agi_callingtns: 0
<IAX2/100-1881>AGI Tx >> agi_dnid: 12345
<IAX2/100-1881>AGI Tx >> agi_rdnis: unknown
<IAX2/100-1881>AGI Tx >> agi_context: from-internal
<IAX2/100-1881>AGI Tx >> agi_extension: 12345
<IAX2/100-1881>AGI Tx >> agi_priority: 2
<IAX2/100-1881>AGI Tx >> agi_enhanced: 0.0
<IAX2/100-1881>AGI Tx >> agi_accountcode: 
<IAX2/100-1881>AGI Tx >> agi_threadid: 140473317776184
<IAX2/100-1881>AGI Tx >> agi_arg_1: prueba4
<IAX2/100-1881>AGI Tx >> agi_arg_2: es
<IAX2/100-1881>AGI Tx >> 
<IAX2/100-1881>AGI Rx << VERBOSE ". .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :." 1
 agi://fastagi:8000,prueba4,es: . .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :.
<IAX2/100-1881>AGI Tx >> 200 result=1
<IAX2/100-1881>AGI Rx << ANSWER
<IAX2/100-1881>AGI Tx >> 200 result=0
<IAX2/100-1881>AGI Rx << SET VARIABLE CHANNEL(language) es
<IAX2/100-1881>AGI Tx >> 200 result=1
<IAX2/100-1881>AGI Rx << VERBOSE "PRUEBA 4 - PLAYBACK AUDIO" 1
 agi://fastagi:8000,prueba4,es: PRUEBA 4 - PLAYBACK AUDIO
<IAX2/100-1881>AGI Tx >> 200 result=1
<IAX2/100-1881>AGI Rx << STREAM FILE tt-monkeys # 1
    -- <IAX2/100-1881> Playing 'tt-monkeys.slin16' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-1881>AGI Tx >> 200 result=0 endpos=260352
<IAX2/100-1881>AGI Rx << SET VARIABLE __VAR_GLOBAL prueba4
<IAX2/100-1881>AGI Tx >> 200 result=1
<IAX2/100-1881>AGI Rx << GET VARIABLE VAR_GLOBAL
<IAX2/100-1881>AGI Tx >> 200 result=1 (prueba4)
<IAX2/100-1881>AGI Rx << VERBOSE "RETURN: ->prueba4<-" 1
 agi://fastagi:8000,prueba4,es: RETURN: ->prueba4<-
<IAX2/100-1881>AGI Tx >> 200 result=1
<IAX2/100-1881>AGI Rx << EXEC DumpChan 
    -- AGI Script Executing Application: (DumpChan) Options: ()

Dumping Info For Channel: IAX2/100-1881:
================================================================================
Info:
Name=               IAX2/100-1881
Type=               IAX2
UniqueID=           1645552001.17
LinkedID=           1645552001.17
CallerIDNum=        100
CallerIDName=       Test
ConnectedLineIDNum= (N/A)
ConnectedLineIDName=(N/A)
DNIDDigits=         12345
RDNIS=              (N/A)
Parkinglot=         
Language=           es
State=              Up (6)
Rings=              0
NativeFormat=       (ulaw)
WriteFormat=        ulaw
ReadFormat=         ulaw
RawWriteFormat=     ulaw
RawReadFormat=      ulaw
WriteTranscode=     No 
ReadTranscode=      No 
1stFileDescriptor=  -1
Framesin=           822 
Framesout=          814 
TimetoHangup=       0
ElapsedTime=        0h0m16s
BridgeID=           (Not bridged)
Context=            from-internal
Extension=          12345
Priority=           2
CallGroup=          
PickupGroup=        
Application=        DumpChan�<IAX2/100-1881>AGI Tx >> 200 result=0
<IAX2/100-1881>AGI Rx << HANGUP
<IAX2/100-1881>AGI Tx >> 200 result=1
<IAX2/100-1881>AGI Tx >> HANGUP
    -- <IAX2/100-1881>AGI Script agi://fastagi:8000 completed, returning 4
<IAX2/100-1881>AGI Tx >> HANGUP
  == Spawn extension (from-internal, 12345, 2) exited non-zero on 'IAX2/100-1881'
    -- Executing [h@from-internal:1] Hangup("IAX2/100-1881", "") in new stack
  == Spawn extension (from-internal, h, 1) exited non-zero on 'IAX2/100-1881'
    -- Hungup 'IAX2/100-1881'
```