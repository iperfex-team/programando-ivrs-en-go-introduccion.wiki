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
mkdir -p /root/programando-ivrs-en-go-introduccion/code/laboratorio3
```


2. Creamos desde el **Visual Studio Code** el archivo.

```bash
code /root/programando-ivrs-en-go-introduccion/code/laboratorio1/laboratorio3.go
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

Vamos a la terminar del contenedor **fastagi-dev** la cual ya tenemos abierta por el laboratorio1 [Docker Attach Shell fastagi-dev](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-fastagi-dev)

```bash
ls -la
cd laboratorio3
go mod init laboratorio3
go mod tidy
go run laboratorio3
```

![go mod init lab3](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/blob/main/images/docker-attach-shell-fastagi-dev-go-run-ejemplo2.png)

Nos cambiamos de terminal al contenedor **asterisk-iax2** la cual ya tenemos abierta por el laboratorio1 [Docker Attach Shell asterisk-iax2](https://github.com/iperfex-team/programando-ivrs-en-go-introduccion/wiki/Laboratorio-1#attach-shell-asterisk-iax2)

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