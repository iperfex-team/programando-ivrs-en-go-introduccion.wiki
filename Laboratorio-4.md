Tomando como partida el laboratorio 3 vamos a agregar un case nuevo al anterior y crear una nueva funcion.

* servermedia
* [switch](https://gobyexample.com/switch) - https://go.dev/play/p/ZkIf9zExZXx
* for
* a.Answer
* a.Verbose
* a.Set
* a.StreamFile
* a.Get
* a.GetData
* a.Exec

1. Creamos el directorio 

```bash
mkdir -p /root/programando-ivrs-en-go-introduccion/code/laboratorio4
```

2. Creamos desde el **Visual Studio Code** el archivo.

```bash
code /root/programando-ivrs-en-go-introduccion/code/laboratorio4/laboratorio4.go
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

}
```

Vamos a la terminar del contenedor **fastagi-dev** la cual ya tenemos abierta por el laboratorio1 [Docker Attach Shell fastagi-dev](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-fastagi-dev)

```bash
ls -la
cd laboratorio4
go mod init laboratorio4
go mod tidy
go run laboratorio4
```

![lab4](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-run-lab4.png
)

Nos cambiamos de terminal al contenedor **asterisk-iax2** la cual ya tenemos abierta por el laboratorio1 [Docker Attach Shell asterisk-iax2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-asterisk-iax2)