
## Sobre Go / GoLang

![Gopher](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/gopher.png)

**Golang** es un lenguaje de programación de código abierto creado por Google. Su enfoque principal es la productividad, algo esencial para quien actúa con sistemas multiplataforma.

**Conocido como Go**, el lenguaje se diferencia de los demás por ser compilado y altamente escalable. Sus creadores lo definen como “simplista”; teniendo en cuenta que facilita la creación de softwares simples, confiables y eficientes.

**Golang, considerado por muchos como el lenguaje del futuro.**

### ¿Qué es Go y para qué sirve?

Go se trata de un lenguaje compilado relativamente joven, por lo cual algunos programadores, tanto principiantes como avanzados, pueden cuestionarse la importancia de invertir recursos y tiempo en estudiarlo. ¿Valdrá la pena hacerlo y, de ser así, cuál es el mejor punto de partida?

Hagamos nuestro primer código en **Go** y veamos su potencial :) https://go.dev/play

![Go Playground](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/go_playground.png)


## Creando nuestro primer Ejemplo: **Hello World**

Desde nuestro **Visual Studio Code** nos conectamos a nuestro servidor de desarrollo utilizando la extensión **Remote - SSH**

**Asterisk AGI library for Go ** - [Link](https://github.com/CyCoreSystems/agi)


### Ejemplo0

Vamos a llamar al interno 12345 para hacer nuestra primera prueba. 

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

Vamos a ejecutar el código fuente desde El contenedor de **Docker fastagi-dev** para ello, desde el menu izquierda hacemos click en el icono de Docker "ballena azul".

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
	"github.com/lordbasex/servermedia"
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

	go servermedia.Start()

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

	case "ivrdemo1":

		IVRDemo1(a)

	default:

		a.Verbose("DEFAULT - VERBOSE", 1)

	}

	a.Hangup()
	//os.Exit(0)
}

func IVRDemo1(a *agi.AGI) {

	getLanguageChannel := a.Variables["agi_arg_2"]
	getUniqueID := a.Variables["agi_uniqueid"]

	if getLanguageChannel == "" {

		a.Set("CHANNEL(language)", "en")

	} else {

		a.Set("CHANNEL(language)", getLanguageChannel)

	}

	a.Answer()
	languageChannel, _ := a.Get("CHANNEL(language)")

	// audio1: IVR demo
	// audio1: Demo de IVR
	a.StreamFile(serverMediaURL+"audio1_"+languageChannel+".wav", "#", 1)
	log.Println("UniqueID: " + getUniqueID + " | StremFile: " + serverMediaURL + "audio1_" + languageChannel + ".wav")

	loop := true
	bye := 0
	for loop {

		if bye == 3 {
			log.Println("UniqueID: "+getUniqueID+" | Loop Final: ", bye)
			a.Verbose("Loop: Final: ", bye)
			loop = false
			break
		}

		//audio2: Please enter a number between 1 and 111
		//audio2: Por favor, ingrese un número entre el 1 y el 111
		a.StreamFile(serverMediaURL+"audio2_"+languageChannel+".wav", "#", 1)
		log.Println("UniqueID: " + getUniqueID + " | StremFile: " + serverMediaURL + "audio2_" + languageChannel + ".wav")

		result, _ := a.GetData("beep", 10000, 3)
		log.Println("UniqueID: "+getUniqueID+" | GetData DTMF: ", result)
		a.Verbose("DTMF RETURN: ->"+result+"<-", 1)

		switch result {

		case "":
			log.Println(a.Variables["agi_network_script"])

			//not_dtmf: We have not registered your entry.
			//not_dtmf: No hemos registrado su ingreso.
			a.StreamFile(serverMediaURL+"not_dtmf_"+languageChannel+".wav", "#", 1)
			bye++

		case "-1":

			log.Println("UniqueID: " + getUniqueID + " | HangUp: aborted")
			loop = false
			break

		case "111":

			//aduio4: Thank you very much for making this demo. Until next time.
			//aduio4: Muchas gracias por hacer esta demo. Hasta la próxima.
			a.StreamFile(serverMediaURL+"audio4_"+languageChannel+".wav", "#", 1)
			log.Println("UniqueID: " + getUniqueID + " | HangUp: completed")
			loop = false
			break

		default:

			//audio3: The number you entered is
			//audio3: El número que usted a ingresado es
			a.StreamFile(serverMediaURL+"audio3_"+languageChannel+".wav", "#", 1)
			a.SayDigits(result, "#")

		}

	}
```