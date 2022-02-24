Tomando como partida el laboratorio 3 vamos a agregar un case nuevo al anterior y crear una nueva función.

* [servermedia](https://github.com/lordbasex/servermedia)
* [switch](https://gobyexample.com/switch) - https://go.dev/play/p/ZkIf9zExZXx
* [for](https://go.dev/play/p/BEKyFaaVsdI) 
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

Ejecutamos el comando:

```bash
asterisk -rvvvvvvvvvvv
```

Y luego activamos el debug de **agi** con el comando **agi set debug on** dentro de la terminal de Asterisk

```bash
voip*CLI> agi set debug on
```

![lab2 asterisk](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-asterisk-iax2-lab2.png)

Realicemos una llamada desde el **Zoiper** a la extensión **12345** y analicemos la salida.


Salida de Asterisk

```bash
bash-5.1# a
Asterisk 18.2.2, Copyright (C) 1999 - 2018, Digium, Inc. and others.
Created by Mark Spencer <markster@digium.com>
Asterisk comes with ABSOLUTELY NO WARRANTY; type 'core show warranty' for details.
This is free software, with components licensed under the GNU General Public
License version 2 and other licenses; you are welcome to redistribute it under
certain conditions. Type 'core show license' for details.
=========================================================================
Connected to Asterisk 18.2.2 currently running on voip (pid = 1)
    -- Accepting AUTHENTICATED call from 172.23.0.1:56024:
    --        > requested format = g723,
    --        > requested prefs = (),
    --        > actual format = ulaw,
    --        > host prefs = (ulaw|alaw|gsm),
    --        > priority = mine
    -- Executing [12345@from-internal:1] NoOp("IAX2/100-10023", "DOCKER ASTERISK FASTAGI GO") in new stack
    -- Executing [12345@from-internal:2] AGI("IAX2/100-10023", "agi://fastagi:8000, ivrdemo1,es") in new stack
AGI Tx >> agi_network: yes
<IAX2/100-10023>AGI Tx >> agi_request: agi://fastagi:8000
<IAX2/100-10023>AGI Tx >> agi_channel: IAX2/100-10023
<IAX2/100-10023>AGI Tx >> agi_language: en
<IAX2/100-10023>AGI Tx >> agi_type: IAX2
<IAX2/100-10023>AGI Tx >> agi_uniqueid: 1645656937.5
<IAX2/100-10023>AGI Tx >> agi_version: 18.2.2
<IAX2/100-10023>AGI Tx >> agi_callerid: 100
<IAX2/100-10023>AGI Tx >> agi_calleridname: Test
<IAX2/100-10023>AGI Tx >> agi_callingpres: 1
<IAX2/100-10023>AGI Tx >> agi_callingani2: 0
<IAX2/100-10023>AGI Tx >> agi_callington: 0
<IAX2/100-10023>AGI Tx >> agi_callingtns: 0
<IAX2/100-10023>AGI Tx >> agi_dnid: 12345
<IAX2/100-10023>AGI Tx >> agi_rdnis: unknown
<IAX2/100-10023>AGI Tx >> agi_context: from-internal
<IAX2/100-10023>AGI Tx >> agi_extension: 12345
<IAX2/100-10023>AGI Tx >> agi_priority: 2
<IAX2/100-10023>AGI Tx >> agi_enhanced: 0.0
<IAX2/100-10023>AGI Tx >> agi_accountcode: 
<IAX2/100-10023>AGI Tx >> agi_threadid: 140543548517176
<IAX2/100-10023>AGI Tx >> agi_arg_1:  ivrdemo1
<IAX2/100-10023>AGI Tx >> agi_arg_2: es
<IAX2/100-10023>AGI Tx >> 
<IAX2/100-10023>AGI Rx << VERBOSE ". .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :." 1
 agi://fastagi:8000, ivrdemo1,es: . .: IPERFEX FASTAGI - Copyright © 2012 - 2022 iPERFEX All Rights Reserved :.
<IAX2/100-10023>AGI Tx >> 200 result=1
<IAX2/100-10023>AGI Rx << SET VARIABLE CHANNEL(language) es
<IAX2/100-10023>AGI Tx >> 200 result=1
<IAX2/100-10023>AGI Rx << ANSWER
<IAX2/100-10023>AGI Tx >> 200 result=0
<IAX2/100-10023>AGI Rx << GET VARIABLE CHANNEL(language)
<IAX2/100-10023>AGI Tx >> 200 result=1 (es)
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio1_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio1_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=22272
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio2_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio2_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=36288
<IAX2/100-10023>AGI Rx << GET DATA beep 0 3
    -- <IAX2/100-10023> Playing 'beep.slin16' (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=123
<IAX2/100-10023>AGI Rx << VERBOSE "DTMF RETURN: ->123<-" 1
 agi://fastagi:8000, ivrdemo1,es: DTMF RETURN: ->123<-
<IAX2/100-10023>AGI Tx >> 200 result=1
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio3_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio3_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=23808
<IAX2/100-10023>AGI Rx << SAY DIGITS 123 #
    -- <IAX2/100-10023> Playing 'digits/1.slin16' (language 'es')
    -- <IAX2/100-10023> Playing 'digits/2.slin16' (language 'es')
    -- <IAX2/100-10023> Playing 'digits/3.slin16' (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio2_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio2_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=36288
<IAX2/100-10023>AGI Rx << GET DATA beep 0 3
    -- <IAX2/100-10023> Playing 'beep.slin16' (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=147
<IAX2/100-10023>AGI Rx << VERBOSE "DTMF RETURN: ->147<-" 1
 agi://fastagi:8000, ivrdemo1,es: DTMF RETURN: ->147<-
<IAX2/100-10023>AGI Tx >> 200 result=1
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio3_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio3_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=23808
<IAX2/100-10023>AGI Rx << SAY DIGITS 147 #
    -- <IAX2/100-10023> Playing 'digits/1.slin16' (language 'es')
    -- <IAX2/100-10023> Playing 'digits/4.slin16' (language 'es')
    -- <IAX2/100-10023> Playing 'digits/7.slin16' (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio2_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio2_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=36288
<IAX2/100-10023>AGI Rx << GET DATA beep 0 3
    -- <IAX2/100-10023> Playing 'beep.slin16' (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=111
<IAX2/100-10023>AGI Rx << VERBOSE "DTMF RETURN: ->111<-" 1
 agi://fastagi:8000, ivrdemo1,es: DTMF RETURN: ->111<-
<IAX2/100-10023>AGI Tx >> 200 result=1
<IAX2/100-10023>AGI Rx << STREAM FILE http://fastagi:8011/audio4_es.wav # 1
    -- <IAX2/100-10023> Playing 'http://fastagi:8011/audio4_es.wav.slin' (escape_digits=#) (sample_offset 1) (language 'es')
<IAX2/100-10023>AGI Tx >> 200 result=0 endpos=37248
<IAX2/100-10023>AGI Rx << HANGUP
<IAX2/100-10023>AGI Tx >> 200 result=1
<IAX2/100-10023>AGI Tx >> HANGUP
    -- <IAX2/100-10023>AGI Script agi://fastagi:8000 completed, returning 4
<IAX2/100-10023>AGI Tx >> HANGUP
  == Spawn extension (from-internal, 12345, 2) exited non-zero on 'IAX2/100-10023'
    -- Executing [h@from-internal:1] Hangup("IAX2/100-10023", "") in new stack
  == Spawn extension (from-internal, h, 1) exited non-zero on 'IAX2/100-10023'
    -- Hungup 'IAX2/100-10023'
voip*CLI> 
```