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

Realicemos una llamada desde el **Zoiper** a la extensión **12345** y analicemos la salida.


Salida de Asterisk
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