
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


