En este laboratorio vamos a utilizar algunos comando de AGI como: 

### AGI Commands

https://wiki.asterisk.org/wiki/display/AST/AGI+Commands

* [VERBOSE](https://wiki.asterisk.org/wiki/display/AST/AGICommand_verbose)
* [ANSWER](https://wiki.asterisk.org/wiki/display/AST/AGICommand_answer)
* [SET VARIABLE](https://wiki.asterisk.org/wiki/display/AST/AGICommand_set+variable)
* [STREAM FILE](https://wiki.asterisk.org/wiki/display/AST/AGICommand_stream+file)
* [HANGUP](https://wiki.asterisk.org/wiki/display/AST/AGICommand_hangup)


1. Creamos el directorio 

```bash
mkdir -p /root/programando-ivrs-en-go-introduccion/code/laboratorio2
```


2. Creamos desde el **Visual Studio Code** el archivo.

```bash
code /root/programando-ivrs-en-go-introduccion/code/laboratorio2/laboratorio2.go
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

/**
* Get env variables
**/
func goDotEnvVariable(key string) string {
	return os.Getenv(key)
}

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
### Inicializar Código

Vamos a la terminar del contenedor **fastagi-dev** la cual ya tenemos abierta por el laboratorio1 [Docker Attach Shell fastagi-dev](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-fastagi-dev)

```bash
ls -la
cd laboratorio2
go mod init laboratorio2
go mod tidy
go run laboratorio2
```

![lab2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-run-lab2.png)

Nos cambiamos de terminal al contenedor **asterisk-iax2** la cual ya tenemos abierta por el laboratorio1 [Docker Attach Shell asterisk-iax2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-asterisk-iax2)

Ejecutamos el comando:

```bash
asterisk -rvvvvvvvvvvv
```

Y luego activamos el debug de **agi** con el comando **agi set debug on** dentro de la terminal de Asterisk

```bash
voip*CLI> agi set debug on
```

![lab2 asterisk](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-lab2.png)
