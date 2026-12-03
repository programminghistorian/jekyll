---
title: "Optimización del proceso de transcripción de documentos históricos con AutoHotkey – abreviaturas, preetiquetado y revisión asistida"
slug: optimizacion-transcripcion-con-autohotkey
layout: lesson
collection: lessons
date: 2026-12-04
authors:
- Miguel Antonio Di Novella
reviewers:
- Alexandra Wingate
- Inmaculada Asensio
editors:
- Nicolás Vaughan
review-ticket: https://github.com/programminghistorian/ph-submissions/issues/707
difficulty: 2
activity: analyzing
topics: [data-manipulation, get-ready, text-encoding]
abstract: En esta lección aprenderás a crear un script de AutoHotkey que agilice la transcripción y el marcado de documentos históricos. Definirás hotkeys y hotstrings para insertar elementos TEI, expandir abreviaturas y abrir tus recursos de trabajo, y crearás funciones que etiqueten el texto seleccionado o conviertan un marcado sencillo en XML-TEI. Al terminar, sabrás además limitar los atajos a determinados programas con `HotIf`, construir una interfaz gráfica mínima para probarlos y compilar tu script como ejecutable portable.
avatar_alt: Una ilustración de una llave ornamentada situada verticalmente en un monograma con las iniciales 'A' y 'H'.
doi: 10.46430/phes0072
---

<div class="alert alert-info">
  <h3>Contexto técnico de esta lección</h3>
  <p><em>Este recuadro ofrece una visión general del contexto técnico de esta lección: el software y los datos que utiliza, el hardware y los servicios que requiere, así como los sistemas operativos en los que se ha probado.</em></p>
  <dl>
    <dt><b>Entornos informáticos compatibles:</b></dt>
    <dd>Microsoft Windows 7 o superior.</dd>
    <dt><b>Compatibilidad probada:</b></dt>
    <dd>Microsoft Windows 10 y Windows 11.</dd>
    <dt><b>Requisitos de hardware o recursos:</b></dt>
    <dd>No se requiere hardware especializado.</dd>
    <dt><b>Software y dependencias:</b></dt>
    <dd markdown="span">AutoHotkey (versión 2.0.29)[^software].</dd>
    <dt><b>Datos:</b></dt>
    <dd>No se requiere ningún conjunto de datos externo.</dd>
    <dt><b>Servicios externos:</b></dt>
    <dd>No se necesitan servicios externos.</dd>
    <dt><b>Testing information:</b></dt>
    <dd>Tested during peer review in [en septiembre de 2026]</dd>
  </dl>
</div>

{% include toc.html %}

## Introducción

Esta lección[^1] se integra en una serie de recursos didácticos de _Programming Historian_ dedicados al empleo de las recomendaciones de la Text Encoding Initiative (en adelante, TEI), basadas en XML, para la codificación de textos. En ellos se abordan cuestiones como la estructura básica de un documento o las formas más adecuadas de organizarlo para obtener mejores resultados en su posterior consulta, tratamiento y publicación. Sin embargo, hay un aspecto importante que todavía no ha sido tratado con la profundidad que merece: el proceso mismo de transcripción de un texto.

Aunque las herramientas de reconocimiento óptico de caracteres ([OCR](https://perma.cc/V5ZP-F2NC), por sus siglas en inglés) son cada vez más eficaces y el desarrollo de sistemas de reconocimiento de texto manuscrito ([HTR](https://perma.cc/RM6T-YNVA), por sus siglas en inglés) permite transcribir semiautomáticamente buena parte de las escrituras históricas, quienes trabajamos con documentos escritos en [letra cortesana o procesal](https://perma.cc/34L3-XVFT) todavía no podemos confiar plenamente en estos mecanismos[^2]. De ahí que, en muchos casos, el proceso de transcripción siga siendo total o parcialmente manual.

Por ello, esta lección pretende ser útil si quieres optimizar tu flujo de transcripción manual o etiquetar un texto procedente de OCR, HTR o, en general, de una transcripción previa a la que todavía no hayas aplicado ningún marcado TEI.

Ahora bien, ¿cómo puede un [_script_](https://perma.cc/9WJ2-KHGT) ayudarnos en nuestras tareas de humanidades digitales? Eso es lo que aprenderás en esta lección con la ayuda de AutoHotkey (en adelante, AHK), un lenguaje de programación para Windows gratuito, de código abierto y orientado a la automatización de tareas y a la creación de [macros](https://perma.cc/PG7M-38RS). Partiendo de ejemplos sencillos, aprenderás a crear un script de AHK para insertar etiquetas TEI, expandir abreviaturas frecuentes y probar el flujo de transcripción en una interfaz de usuario mínima.

Esta herramienta cuenta con antecedentes en el ámbito de la traducción[^3], y nuestra propuesta pretende ser una solución inspirada en los principios de la computación mínima (_minimal computing_)[^4].

## Objetivos

Una vez finalizada la lección, esperamos que puedas:

- Instalar y configurar AHK en Windows para automatizar tus tareas de transcripción.
- Definir 'hotkeys' personalizadas para etiquetar selecciones, transformar texto y abrir programas o recursos web.
- Crear tus propias 'hotstrings' para desarrollar abreviaturas e insertar fragmentos de texto o estructuras basadas en TEI.
- Adaptar y ampliar el script que te proporcionamos según tus necesidades, creando tu propio flujo de trabajo y convirtiéndolo en un ejecutable para que lo puedas usar en más de un computador.
- Opcionalmente, crear una interfaz gráfica sencilla.

## ¿Qué debes saber?

Al tratarse de una lección centrada en la edición de textos con TEI, te recomendamos que antes hayas leído las dos lecciones de Nicolás Vaughan, tituladas _Introducción a la codificación de textos en TEI_([parte 1](/es/lecciones/introduccion-a-tei-1) y [parte 2](/es/lecciones/introduccion-a-tei-2)), y la guía de Susanna Allés-Torrent, titulada [_Introducción a la Text Encoding Initiative_](https://perma.cc/8N9R-67H7). Si después quieres visualizar tus resultados _online_, también puedes consultar la lección de Gabriel Calarco y Gimena del Río Riande sobre [CETEIcean](/es/lecciones/publicar-archivos-tei-ceteicean).

En particular, para la sección dedicada a las funciones, conviene que tengas algunas nociones básicas de programación. No necesitas experiencia avanzada: los fragmentos de código estarán acompañados de una explicación paso a paso. Sin embargo, te resultará útil entender qué es una función y cómo operan estructuras condicionales como `if`, puesto que AHK comparte algunos principios con otros lenguajes de programación como Python o R. Para reforzar estos conceptos, te recomendamos consultar las lecciones de William J. Turkel y Adam Crymble, [Reutilización de código y modularidad en Python](/es/lecciones/reutilizacion-de-codigo-y-modularidad) y [De HTML a lista de palabras (parte 2)](/es/lecciones/de-html-a-lista-de-palabras-2).

## ¿Qué necesitas?

El primer requisito es disponer de un computador con Windows. Aunque AHK es gratuito y de código abierto, su dependencia de este sistema operativo limita el alcance de la lección y excluye a quienes trabajan exclusivamente en otros sistemas. Sin embargo, hemos elegido esta herramienta porque permite automatizar tareas mediante scripts breves, sin necesidad de instalar entornos de programación complejos ni disponer de conocimientos avanzados. De este modo, ofrece a una amplia audiencia de humanidades digitales una vía accesible de entrada a la automatización, ya que Windows es el [sistema operativo para computadores de escritorio y portátiles más utilizado en el mundo](https://perma.cc/4FAN-UFWU)[^5].

Además de AHK, necesitarás contar con un editor de texto plano. Aunque podrías utilizar el Bloc de notas de Windows, conviene trabajar con un editor que cuente con funcionalidades avanzadas, como [Notepad++](https://notepad-plus-plus.org/) o [Visual Studio Code](https://code.visualstudio.com/), ya que facilitará la lectura y edición del código de tu script.

El primer paso, entonces, es acceder a la página oficial de [AutoHotkey](https://www.autohotkey.com/) e instalar el programa en tu computador. Los archivos creados para AHK tendrán la extensión `.ahk`. Utilizaremos AutoHotkey 2 porque la versión 1 está desaconsejada por su desarrollador y porque la versión más reciente incorpora numerosas mejoras y funcionalidades nuevas[^6].

Instalado AHK, puedes abrir AutoHotkey Dash, su interfaz de inicio. Allí verás varias opciones; sin embargo, por ahora solo nos interesa crear un nuevo script.

<div class="alert alert-info">
Algunos antivirus pueden identificar AHK o los scripts que hayas creado con esta herramienta como potencialmente peligrosos. Por ello, obtén siempre el programa desde la web oficial y comprueba el origen de cualquier script de terceros antes de ejecutarlo.
</div>

## ¿Qué son las 'hotkeys' y 'hotstrings'? Aprende con tu primer script

Buena parte de lo que encontrarás en esta sección se basa en la [explicación introductoria de tidbit](https://perma.cc/8GN2-TTZH), aunque aquí ajustaremos sus indicaciones al objetivo de esta lección. Te recomendamos consultarla no solo para resolver dudas, sino también para ampliar tus conocimientos y aprovechar al máximo las posibilidades de AHK.

Lo primero que haremos será crear una carpeta en Windows, que llamaremos `ahk_scripts`. Puedes elegir la ubicación que prefieras. Una vez hecho esto, puedes crear tu script de dos formas:

1. Desde AutoHotkey Dash: en este caso, deberás seleccionar la opción **New script**, indicar un nombre para el archivo, elegir la carpeta de destino y marcar la opción **Minimal for v2**, plantilla que introduce la instrucción `#Requires AutoHotkey v2.0`.

2. Desde la carpeta `ahk_scripts`: para ello, busca la opción **Nuevo** y, después, **AutoHotkey script** o similar. A continuación, asigna un nombre al archivo y añade al comienzo la línea `#Requires AutoHotkey v2.0`.

Nuestro script se llamará `ph_script.ahk`. A lo largo de la lección, incorporaremos los ejemplos a este mismo archivo, salvo aquellos que puedan generar conflicto, algo que te indicaremos cuando corresponda.

Una vez indicado que el archivo debe ejecutarse con AHK 2, aprenderás dos conceptos básicos para empezar a trabajar con este lenguaje: las 'hotkeys' y las 'hotstrings'.

### Hotkey

Las primeras seguramente te resultarán familiares, aunque no las hayas llamado así hasta ahora. Una 'hotkey' es una combinación de teclas que permite ejecutar una acción o comando, como ocurre con las combinaciones habituales para copiar con _Ctrl + C_ o pegar con _Ctrl + V_. Como ves, ¡ya utilizabas 'hotkeys' sin saberlo!

Antes de ver cómo configurar una 'hotkey', conviene que conozcas cómo se representan en AHK algunas teclas especiales, como _Ctrl_, _Windows_, _Alt_ o _Shift_. Para ello, utilizaremos una versión modificada de la tabla para principiantes de tidbit:

| Tecla | Representación en AHK 2 |
|---|---|
| `Windows` | `#` (almohadilla o numeral) |
| `Alt` | `!` (signo de exclamación de cierre) |
| `Ctrl` | `^` (acento circunflejo) |
| `Shift` | `+` (signo de suma) |

Puedes consultar el resto de combinaciones posibles en la [documentación de AutoHotkey](https://perma.cc/6BDV-7S92).

De igual manera, como ocurre en otros lenguajes de programación, AHK cuenta con funciones que permiten ejecutar distintas acciones. Por ahora, nos centraremos en dos funciones que usaremos en los primeros ejemplos:

| Función | Para qué sirve |
|---|---|
| `Send` | Envía pulsaciones de tecla o clics simulados a la ventana activa. |
| `Run` | Ejecuta un programa externo o abre una URL en el navegador predeterminado. |

<div class="alert alert-info">
De aquí en adelante usaremos <code>SendText</code>, una variante de <code>Send</code> destinada a enviar texto literal y, por ello, más adecuada en buena parte de los contextos que veremos, porque evita que determinados caracteres se interpreten como teclas o pulsaciones especiales.
</div>

Asimismo, debes conocer una parte esencial de la sintaxis de AHK: los dobles dos puntos (`::`). En una 'hotkey', lo situado a la izquierda de los dobles dos puntos indica la combinación de teclas que debes pulsar. Lo situado a la derecha, o dentro del bloque delimitado por llaves (`{}`), indica la acción que se ejecutará.

Dicho esto, creemos nuestra primera 'hotkey'. Para ello, abre el archivo que acabas de crear y escribe la siguiente línea. Con `Ctrl + Alt + H`, escribiremos en la ventana activa nuestro 'Hola, mundo':

```ahk
^!h::SendText "Hola, mundo"
```
También puedes escribir la misma instrucción entre llaves, en forma de bloque:

```ahk
^!h::
{
    SendText "Hola, mundo"
}
```
Recuerda: no uses ambas formas en el mismo script, solo una de ellas. Guárdalo y ejecútalo como lo harías con cualquier otro archivo asociado a un programa en Windows. En caso de que la extensión `.ahk` no estuviese asociada automáticamente con AHK, deberás seleccionar AutoHotkey en el listado de opciones que te ofrecerá Windows para abrir el archivo. Después, abre cualquier campo de texto y presiona _Ctrl + Alt + H_: ¡es tu primera 'hotkey' en funcionamiento!

A partir de este punto, utilizaremos como ejemplo guía un fragmento de texto propuesto por Nicolás Vaughan en la parte 1 de su lección [Introducción a la codificación de textos en TEI](/es/lecciones/introduccion-a-tei-1):

> Hay muchas formas de codificar un texto. Por ejemplo, podemos encerrar entre asteriscos simples los nombres propios de personas: 'Simón Bolívar', 'Soledad Acosta', etc. Y entre asteriscos dobles los de lugares: 'Bogotá', 'Framingham', etc. Podemos también usar guiones bajos para indicar los nombres de obras y de libros: 'La divina comedia', 'Cien años de soledad', etc. Estos signos sirven para etiquetar o marcar el texto que encierran, para así identificar en el texto un determinado contenido. Como es fácil de imaginar, las posibilidades de codificación son casi infinitas.

A medida que avancemos, tomaremos fragmentos de este texto para ver cómo AHK nos puede ayudar en el proceso de marcado y automatización.

Hagamos ahora algo más específico para un flujo de trabajo orientado a la edición TEI: introduciremos los elementos `<gap>` y `<supplied>`. Las pautas del estándar TEI P5 definen el primero de ellos así:

<blockquote markdown="span">
`<gap>` (gap) indica un punto donde algún material ha sido omitido en una transcripción, bien por criterios de edición descritos en el encabezado TEI, bien como parte de una práctica habitual, o bien porque el material es ilegible o incomprensible [^7].
</blockquote>

Normalmente, este elemento puede contener atributos como `reason` o `agent`. Para este ejemplo, asumiremos que en nuestra edición solo nos interesa marcar, dentro de `<gap>`, el motivo del vacío:

```ahk
!g::SendText '<gap reason=""/>'
```
En este caso, `Alt + G` insertará lo siguiente:

```xml
<gap reason=""/>
```

Por otro lado, el elemento `<supplied>` se define como sigue:

<blockquote markdown="span">
`<supplied>` (supplied) indica fragmentos de texto añadidos por el transcriptor o por el revisor en el lugar donde el original es ilegible porque presenta daños físicos, lagunas o por otros motivos [^8].
</blockquote>
    
Nuevamente, incluiremos solo el atributo `reason`:

```ahk
!s::SendText '<supplied reason=""></supplied>'
```
Como ves, el procedimiento es sencillo, aunque sería mucho más cómodo que el cursor se colocara directamente donde vamos a escribir. Para ello, podemos combinar dos instrucciones, una con `SendText` y la otra con `Send`: la primera inserta el texto literal, mientras que la segunda permite indicar que el cursor debe moverse tantas veces como queramos. En este caso, lo desplazamos hacia la izquierda, de manera que quede dentro del entrecomillado del atributo `reason`:

```ahk
!s::
{
    SendText '<supplied reason=""></supplied>'
    Send "{Left 13}"
}
```

<div class="alert alert-warning">
El valor de <code>{Left N}</code> dependerá de la etiqueta de apertura; si cambias su nombre, deberás recalcular el número de desplazamientos a la izquierda que necesites.
</div>

En este caso, es necesario usar llaves, ya que nuestro script combina dos acciones. No olvides que no puedes usar una misma 'hotkey' en dos ocasiones: modifica o elimina la anterior.

Ahora vamos a conocer la función `Run`. Como indicamos en la tabla, esta función permite abrir programas instalados en el computador, pero también puede utilizarse para abrir enlaces web. Por ejemplo, para abrir una página web con una combinación de teclas, puedes escribir:

```ahk
!1::Run "https://www.google.com"
```

Para abrir un programa, debes indicar el nombre del ejecutable (`.exe`). Por ejemplo, para abrir el Bloc de notas:

```ahk
!2::Run "notepad.exe"
```

<div class="alert alert-warning">
En el caso de programas de terceros, conviene comprobar el nombre exacto del archivo del programa en la carpeta donde fue instalado y, si es necesario, indicar la ruta completa.
</div>

Abrir un único acceso directo puede ser útil, pero la mayor utilidad de la función `Run` aparece cuando necesitas abrir varios recursos que forman parte de tu flujo de trabajo. Por ejemplo, supongamos que necesitas abrir el Portal de Archivos Españoles (PARES) para buscar documentación, el _Diccionario de abreviaturas novohispanas_ (DICABENOVO) y LibreOffice Writer para transcribir:

```ahk
!3::
{
    Run "https://pares.cultura.gob.es/"
    Run "https://www.iifilologicas.unam.mx/dicabenovo/"

    try {
        Run "swriter.exe" ; LibreOffice Writer
    }
    catch {
        Run "soffice.exe --writer"
    }
}
```

<div class="alert alert-info">
Los comentarios deben ir precedidos de un punto y coma, como en el ejemplo anterior: <code>; LibreOffice Writer</code>.
</div>

Siempre podrás pausar o cerrar tu script desde el área de notificación de Windows. Asimismo, la opción de recarga te permite aplicar los cambios realizados en el contenido del script sin necesidad de cerrarlo y abrirlo de nuevo. Por tanto, si añades una nueva 'hotkey', bastará con recargar para poder utilizarla.

### Hotstrings

Pasemos ahora a las 'hotstrings'. A diferencia de las 'hotkeys', no se activan mediante una combinación de teclas, sino al escribir una determinada secuencia de caracteres. Su uso es más localizado, porque básicamente se emplean para expandir abreviaturas, palabras o frases frecuentes mientras escribes.

La sintaxis es sencilla: entre el primer y el segundo par de dos puntos escribimos la abreviatura que queremos desarrollar y, después del segundo par, el texto que AHK debe insertar. Vamos a hacer una pequeña prueba con _Programming Historian_, que abreviaremos como `ph`:

```ahk
::ph::Programming Historian
```

Escribe ahora `ph` en cualquier campo de texto y pulsa una tecla de cierre, como espacio, punto o salto de línea. Verás que AHK sustituye automáticamente la abreviatura por _Programming Historian_. Mira lo que pasa si añadimos un asterisco después de los primeros dos puntos:

```ahk
:*:ph::Programming Historian
```

La opción `*` hace que la 'hotstring' se active inmediatamente al completar la secuencia, sin necesidad de pulsar después un punto, un espacio, la tecla _Enter_ u otro carácter de cierre. Recuerda no dejar las dos versiones de la 'hotstring' en el script: no funcionará.

Como habrás observado, puedes aplicar este procedimiento a cualquier abreviatura frecuente, histórica o no. En tareas como la transcripción manual, resulta especialmente conveniente cuando necesites expandir las que provienen de recursos como el DICABENOVO, o insertar formas ya adaptadas a las necesidades de tu corpus (tu colección de textos), incluyendo las etiquetas que quieras aplicar desde el inicio.

Según las directrices TEI P5, utilizamos el elemento `<ex>` para marcar las letras añadidas por quien edita durante el desarrollo de una abreviatura[^9]. Veamos un ejemplo con la palabra _ulteriormente_ y una de sus posibles abreviaturas, tomada del DICABENOVO.

<div class="alert alert-info" markdown="span">
Recuerda que la edición en TEI admite múltiples soluciones. Por ejemplo, puedes representar conjuntamente la forma original y su desarrollo mediante la estructura `<choice><abbr>…</abbr><expan>…</expan></choice>`. Sin embargo, en esta lección usamos `<ex></ex>` porque nuestro objetivo es marcar únicamente las letras suplidas en el interior de la palabra.
</div>

En un texto podemos encontrar la forma abreviada _ulteriormte_. Si queremos transcribirla con la abreviatura desarrollada y marcada en TEI, podemos representarla así: `ulteriorm<ex>en</ex>te`. Para automatizar este proceso, podríamos emplear la siguiente 'hotstring':

```ahk
:*:ulte.::ulteriorm<ex>en</ex>te
```

En casos como este, conviene evitar secuencias de activación demasiado largas. Es preferible reducirlas al mínimo necesario y asegurarse de evitar que entren en conflicto con otras formas similares. En el DICABENOVO encontramos, por ejemplo, _ulteriormente_, _últimamente_ y _último_. Además, añadiremos _última_, con las que ampliaremos el ejemplo anterior (que no debes volver a añadir). No tienes por qué seguir exactamente esta propuesta, pero una posible solución sería la siguiente:

```ahk
:*:ulte.::ulteriorm<ex>en</ex>te
:*:ulti.::ultimam<ex>en</ex>te
:*:ulto.::ult<ex>im</ex>o
:*:ulta.::ult<ex>im</ex>a
```

Otra posibilidad es usar como secuencia de activación la abreviatura original delimitada por caracteres especiales, como el punto y coma (te hemos dejado en el script descargable ambas opciones). Por ejemplo:

```ahk
:*:;ulte;::ulteriorm<ex>en</ex>te
:*:;ulti;::ultimam<ex>en</ex>te
:*:;ulto;::ult<ex>im</ex>o
:*:;ulta;::ult<ex>im</ex>a
```

Ahora, ¡haz la prueba en cualquier campo de texto! Como actividad, te proponemos trabajar con una letra del DICABENOVO, la que prefieras. El objetivo es que practiques la creación de 'hotstrings' y reflexiones sobre cómo puedes adaptarlas a las necesidades de tu corpus. En el script de ejemplo que acompaña a esta lección encontrarás desarrollada la letra U.

Combinando todo lo que hemos aprendido hasta ahora, podríamos crear algo similar al autocompletado que usan los entornos de programación para preetiquetar entidades como nombres, lugares o títulos de obras:

```ahk
:*:@n::<persName></persName>{Left 11}
:*:@p::<placeName></placeName>{Left 12}
:*:@t::<title></title>{Left 8}
```

De este modo, puedes abrir y cerrar automáticamente una etiqueta en cualquier campo de texto y colocar el cursor dentro de ella para seguir escribiendo.

También podríamos aprovechar una 'hotstring' para almacenar una plantilla básica para documentos TEI, como la propuesta por Nicolás Vaughan en [Introducción a la codificación de textos en TEI](/es/lecciones/introduccion-a-tei-1), y crearla desde cero en pocos segundos. Para hacerlo correctamente, conviene que antes conozcas qué son y cómo trabajan las funciones en AHK.

### Funciones

Como en otros lenguajes de programación, en AHK podemos crear funciones reutilizables. Una función permite agrupar un conjunto de instrucciones bajo un nombre para ejecutarlas más de una vez sin tener que reescribir todo el código.

En esta lección utilizaremos funciones para automatizar tareas frecuentes de transcripción y marcado: envolver un fragmento o término seleccionado con etiquetas TEI, convertir texto a mayúsculas o minúsculas e insertar notas predefinidas. Empezaremos con un caso sencillo: envolver una selección con una etiqueta de apertura y otra de cierre.

#### Limitar el funcionamiento de los atajos

Vamos a seguir trabajando con el script que creamos en la sección anterior. Mantendremos `#Requires AutoHotkey v2.0` como primera línea del archivo y le añadiremos algunas líneas generales al inicio:

```ahk
#Requires AutoHotkey v2.0
#SingleInstance Force
SetTitleMatchMode "RegEx"
```

La primera línea indica que el archivo requiere AHK 2. La segunda previene que se abran varias copias del mismo _script_. La tercera habilita el uso de [expresiones regulares](https://perma.cc/RS4M-KET9) para comprobar los nombres y títulos de las ventanas. A diferencia de las dos primeras, que son directivas, `SetTitleMatchMode` es una función, por lo que no precisa almohadilla al inicio.

Anteriormente indicamos que las 'hotkeys' podían utilizarse en cualquier campo de texto. Sin embargo, no siempre queremos que se ejecuten en todos los programas de nuestro computador. Para limitar su funcionamiento, hemos desarrollado una función que comprueba si la ventana activa corresponde a uno de los editores autorizados o a la interfaz de prueba, para que no interfieran en el resto del sistema:

```ahk
isEditorActive() {
    return WinActive("ahk_exe soffice\.(exe|bin)")
        || WinActive("ahk_exe notepad\+\+\.exe")
        || WinActive("ahk_exe notepad\.exe")
        || WinActive("ahk_class Notepad")
        || WinActive("^Prueba de script PH AHK$")
}

#HotIf isEditorActive()
```

Al habilitar las expresiones regulares en nuestro código, hemos tenido que anteponer una barra invertida a algunos caracteres especiales de los nombres de los programas, motivo por el cual el código parece más complejo de lo que es en realidad. Por otro lado, se usa la función `WinActive` para comprobar si la ventana activa corresponde a alguno de los programas o ventanas que aparecen entre paréntesis.

La función `isEditorActive()` devuelve internamente un valor verdadero (que no se muestra al usuario) cuando está activa una ventana de LibreOffice Writer, Notepad++, el Bloc de notas (si usas la versión moderna, desactiva el autocorrector, ya que hemos comprobado que puede entrar en conflicto con los scripts) o la interfaz del script que crearemos más adelante (así sabe cuándo activarse y cuándo no). `#HotIf` usa el resultado como condición para activar las 'hotkeys' y 'hotstrings' que definiremos posteriormente solo cuando una de esas ventanas esté activa.

Como anteriormente hemos establecido `SetTitleMatchMode "RegEx"`, los nombres de los archivos de los programas también se interpretan como expresiones regulares. Por ello, recuerda añadir siempre la barra invertida antes de los caracteres especiales (como los puntos o los signos de suma), cuando pretendas que se interpreten literalmente. De no hacerlo, puede que tu script no se ejecute correctamente.

`#HotIf` es una directiva dependiente de su posición en el script, lo que quiere decir que todas las 'hotkeys' y 'hotstrings' escritas después de `#HotIf isEditorActive()` estarán sometidas a esa condición. Para cerrar este bloque y recuperar el funcionamiento global, debes añadir la directiva `#HotIf` sin ninguna condición.

En nuestro script, las 'hotkeys' destinadas a abrir programas o recursos web se encuentran después de la directiva `#HotIf` escrita sola, para que puedas utilizarlas cuando quieras, incluso si ninguno de los editores definidos esté activo. En el siguiente fragmento reproducimos nuevamente la 'hotkey' `!3` únicamente para mostrar su posición en el script, así como anticipamos `^!x`, que explicaremos más adelante:

```ahk
; |----------------------MARCADO SENCILLO A TEI-XML---------------------------|

^!x::convertSimpleMarkup()

#HotIf

; |----------------------HOTKEY ESCAPADA---------------------------|

!3::
{
    Run "https://pares.cultura.gob.es/"
    Run "https://www.iifilologicas.unam.mx/dicabenovo/"

    try {
        Run "swriter.exe" ; LibreOffice Writer
    }
    catch {
        Run "soffice.exe --writer"
    }
}
```

Como actividad exploratoria, te animamos a que muevas el `#HotIf` para ver cómo se comportan las 'hotkeys' y 'hotstrings' dentro o fuera de la condición.

#### Crear un etiquetador con `tagger()`

Imagina la siguiente situación: tienes un texto parcialmente editado con TEI, pero todavía no has etiquetado sus entidades (nombres de personas, lugares u obras) y no es posible hacerlo de forma automática. Podríamos crear una 'hotkey' para cada etiqueta, pero sería poco práctico: todas ellas seguirían la misma lógica y, además, aumentaría el riesgo de errores. Para evitar esta repetición, crearemos nuestra propia función, llamada `tagger()`.

##### Lo que hace `tagger()`

Conozcamos primero la función en su totalidad y, posteriormente, la explicaremos en detalle:

```ahk
tagger(openTag, closeTag) {
    releaseModifiers()

    savedClipboard := ClipboardAll()   ; guarda el portapapeles
    A_Clipboard := ""                  ; lo limpia
    Send "^c"                          ; copia la selección

    if !ClipWait(0.3) {
        A_Clipboard := savedClipboard
        return
    }

    selectedText := A_Clipboard
    A_Clipboard := savedClipboard      ; restaura el portapapeles original

    ; Si no hay texto seleccionado, termina la función
    if (selectedText = "")
        return

    ; Escribe los elementos y el texto seleccionado
    SendText(openTag . selectedText . closeTag)
}
```

Con esta función podemos seleccionar cualquier texto y escribir alrededor de él las etiquetas que deseemos, dependiendo de la combinación de teclas que usemos. Para ello, `tagger()` recibe dos valores: el primero es la etiqueta de apertura y el segundo la de cierre.

Vamos a definir las 'hotkeys' de los etiquetadores de `<persName>`, `<placeName>` y `<title>`, de manera que podamos llamar a la función con un atajo:

```ahk
!n::tagger("<persName>", "</persName>")
!p::tagger("<placeName>", "</placeName>")
!t::tagger("<title>", "</title>")
```

Recuerda: lo que está a la izquierda de los dobles dos puntos (`::`) son las teclas que debemos pulsar. A la derecha de ellos, definimos la acción que deberá ejecutar AHK. Como puedes ver, los valores van a reemplazar los parámetros `openTag` (por `<persName>`) y `closeTag` (por `</persName>`). Por tanto, si seleccionamos un fragmento de texto, por ejemplo un nombre propio como Simón Bolívar, se convertirá en:

```xml
<persName>Simón Bolívar</persName>
```

##### Cómo funciona `tagger()`

Ahora bien, ¿qué hace `releaseModifiers()` en nuestro código? Se trata de una función esencial para evitar un problema frecuente en AHK: que las teclas _Ctrl_ o _Alt_ permanezcan "presionadas" después de ejecutar la 'hotkey'. Esto lo evitaremos con `releaseModifiers()`:

```ahk
releaseModifiers() {
    ; Libera los modificadores antes de enviar otras combinaciones
    KeyWait "Alt", "T1"
    KeyWait "Ctrl", "T1"
    Send "{Alt Up}{Ctrl Up}"
}
```

Llamándola al inicio de nuestras funciones, primero se espera a que se suelten físicamente las teclas _Ctrl_ y _Alt_ con `KeyWait`. En nuestro caso, hemos añadido la opción `"T1"`, que fija un tiempo máximo de espera (en este caso, un segundo) para evitar que la función quede bloqueada si el sistema interpreta que alguna de ellas sigue pulsada. Luego, `Send "{Alt Up}{Ctrl Up}"` envía una instrucción mediante la cual se fuerza su liberación antes de simular otras combinaciones (aunque podrían ser las que quieras, nosotros solo citamos estas porque son las empleadas en el script).

Por otro lado, uno de los inconvenientes de trabajar con el [portapapeles](https://perma.cc/L9J7-VR32) es que puede darse el caso de querer utilizarlo a la par que usamos el etiquetador. Entonces, ¿cómo usamos el etiquetador sin perjudicar el portapapeles? Para eso tenemos la línea: `savedClipboard := ClipboardAll()`. Esta instrucción permite guardar de forma temporal el contenido actual del portapapeles y, posteriormente, restaurar lo que estuviese copiado. De ese modo no se pierde el flujo de trabajo aunque el etiquetado use el portapapeles.

`A_Clipboard := ""` deja el portapapeles vacío, asegurándonos así de que el contenido copiado coincide con el seleccionado. A continuación, con `Send "^c"` simulamos la acción _Ctrl + C_, es decir, copiamos al portapapeles el texto que tenemos seleccionado.

Por otro lado, si la copia se ha realizado correctamente, el contenido se guarda en la variable `selectedText` y se restaura el portapapeles original con `A_Clipboard := savedClipboard`. A continuación, el script comprueba nuevamente si el texto está vacío. Si no hay texto seleccionado o la copia falla (esperando tres décimas de segundo mediante la condición `if !ClipWait(0.3)`), la función se detiene, evitando crear así etiquetas fantasma.

Hechas todas estas comprobaciones, pasamos al etiquetado en sí, que se realiza en la operación final:

```ahk
SendText(openTag . selectedText . closeTag)
```

Con esta acción nos aseguramos de que AHK componga la siguiente estructura: etiqueta de apertura + texto seleccionado + etiqueta de cierre. Estas partes se concatenan mediante el operador `.` (punto).

Ahora, crea tus propias 'hotkeys' y añade las funciones `tagger()` y `releaseModifiers()` a tu script.

#### Convertir texto a mayúsculas y minúsculas

Otras dos funciones útiles durante el proceso son las de conversión a mayúsculas y minúsculas. Aunque los procesadores de texto ya las incluyen, a veces resulta más cómodo seleccionar el texto y pulsar una combinación de teclas. Antes de definir estas funciones, asignaremos un atajo a cada una:

```ahk
!u::convertSelection("upper") ; mayúsculas
!l::convertSelection("lower") ; minúsculas
```

Para ello, usamos la función `convertSelection()` que sigue una lógica muy parecida a la empleada en el etiquetador `tagger()` explicado anteriormente, pero se fija en si recibe el valor `upper` o `lower`:

```ahk
convertSelection(mode) {
    releaseModifiers()

    savedClipboard := ClipboardAll()
    A_Clipboard := ""
    Send "^c"

    if !ClipWait(0.3) {
        A_Clipboard := savedClipboard
        return
    }

    selectedText := A_Clipboard
    A_Clipboard := savedClipboard

    if (selectedText = "")
        return

    if (mode = "upper")
        SendText(StrUpper(selectedText))
    else if (mode = "lower")
        SendText(StrLower(selectedText))
    else
        SendText(selectedText)
}
```

En caso de recibir el primero, aplica `SendText(StrUpper(selectedText))`, pasándolo a mayúsculas, mientras que en el segundo caso aplica `SendText(StrLower(selectedText))` y lo convierte en minúsculas. Si no recibe ninguno de los anteriores, lo deja igual: `SendText(selectedText)`[^10].

Una vez copiado el texto seleccionado, restaura el portapapeles original, convierte a mayúsculas o minúsculas y, finalmente, introduce el resultado con `SendText()`. Al inicio, con `releaseModifiers()`, nos aseguramos de liberar preventivamente las teclas _Alt_ y _Ctrl_. En el script que acompaña esta lección podrás llamar a estas funciones con _Alt + U_ (convertir a mayúsculas) y _Alt + L_ (convertir a minúsculas).

#### Insertar notas

Otra función que consideramos útil es la que permite incluir notas en el texto de forma sistemática. En la transcripción paleográfica (es decir, aquella en la que intentamos ser lo más fieles al texto posible), normalmente es necesario añadir notas o comentarios. Para ello, hemos creado la función `insertNote()`, llamada mediante _Alt + C_, la cual inserta un texto definido previamente en la ventana en la que estemos trabajando:

```ahk
!c::insertNote("<note>[nota de edición]</note>")

insertNote(noteText) {
    releaseModifiers()
    SendText(noteText)
}
```

De este modo, al pulsar la combinación _Alt + C_ obtendremos:

```xml
<note>[nota de edición]</note>
```

#### Plantilla TEI

Retomemos ahora la plantilla propuesta por Nicolás Vaughan. Podemos almacenarla en una 'hotstring' e insertarla con una secuencia sencilla. A continuación, te dejamos nuestra propuesta:

```ahk
:*:tei.xml::
{
    template := '
(
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model
  href="http://www.tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng"
  type="application/xml"
  schematypens="http://relaxng.org/ns/structure/1.0"
?>
<?xml-model
  href="http://www.tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng"
  type="application/xml"
  schematypens="http://purl.oclc.org/dsdl/schematron"
?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
  <teiHeader>
    <fileDesc>
      <titleStmt>
        <title>Título del documento</title>
      </titleStmt>
      <publicationStmt>
        <p>
          Información sobre la publicación de este documento (no de su fuente).
        </p>
      </publicationStmt>
      <sourceDesc>
        <p>Información sobre la fuente de este documento.</p>
      </sourceDesc>
    </fileDesc>
  </teiHeader>
  <text>
    <body>
      <p>Algo de texto aquí.</p>
    </body>
  </text>
</TEI>
)'

    savedClipboard := ClipboardAll()
    A_Clipboard := template

    if ClipWait(1) {
        Send "^v"
        Sleep 100
    }

    A_Clipboard := savedClipboard
}
```

En este caso, usamos la 'hotstring' `tei.xml` y, para evitar que se pegue incorrectamente, la almacenamos en una variable `template` porque, de otra forma, perdería el formato original. Además, hemos añadido dos pausas de seguridad: una para asegurarnos de que el portapapeles reciba toda la plantilla `ClipWait(1)` y otra para comprobar que la pueda pegar completamente antes de restaurar el portapapeles `Sleep 100`, ya que es un fragmento relativamente largo.

#### Transformar símbolos sencillos en etiquetas TEI

Esta lógica de trabajo se puede aplicar a casi cualquier etiqueta. Pensemos, por ejemplo, en entidades como nombres de persona, lugares o títulos de obras. Retomemos nuestro ejemplo guía, en el que se emplean asteriscos simples, dobles y guiones bajos. A partir de estos símbolos, podemos transformarlos automáticamente con AHK mediante expresiones regulares presionando _Ctrl + Alt + X_:

```ahk
^!x::convertSimpleMarkup()

convertSimpleMarkup() {
    releaseModifiers()

    savedClipboard := ClipboardAll()
    A_Clipboard := ""
    Send "^c"

    if !ClipWait(1) {
        A_Clipboard := savedClipboard
        return
    }

    text := A_Clipboard
    A_Clipboard := savedClipboard

    text := RegExReplace(
        text,
        "\*\*([^*]+)\*\*",
        "<placeName>$1</placeName>"
    )
    text := RegExReplace(
        text,
        "(?<!\*)\*([^*]+)\*(?!\*)",
        "<persName>$1</persName>"
    )
    text := RegExReplace(
        text,
        "_([^_]+)_",
        "<title>$1</title>"
    )

    SendText(text)
}
```

De forma resumida, las expresiones regulares recogidas en el código hacen lo siguiente:

<div class="table-wrapper" markdown="block">

| Expresión regular | Qué busca | Resultado |
|----|----|----|
| `\*\*([^*]+)\*\*` | Texto entre dobles asteriscos: `**Bogotá**` | `<placeName>Bogotá</placeName>` |
| `(?<!\*)\*([^*]+)\*(?!\*)` | Texto entre asteriscos simples: `*Simón Bolívar*` | `<persName>Simón Bolívar</persName>` |
| `_([^_]+)_` | Texto entre guiones bajos: `_La divina comedia_` | `<title>La divina comedia</title>` |
| `$1` | Recupera el texto capturado dentro de los signos | Conserva el contenido original dentro de la etiqueta |

</div>

<div class="alert alert-info" markdown="span">
Esta función interpreta cualquier texto delimitado por guiones bajos como un título y lo convierte en `<title>`. Por ello, evita aplicarla sobre selecciones con nombres de archivo (por ejemplo, `datos_limpios_finales.txt`) o identificadores en `snake_case`, ya que también serían transformados. También ten en cuenta que `SendText()` inserta el resultado simulando la escritura carácter a carácter. Aunque es suficiente para fragmentos breves, con selecciones muy largas el proceso puede ralentizarse o verse interrumpido si se pulsa alguna tecla durante la inserción. Por ello, úsala solo sobre párrafos o fragmentos de tamaño moderado.
</div>

Estas líneas de código permiten que, al seleccionar esos fragmentos de texto, podamos convertirlos automáticamente a etiquetas TEI.

#### Opcional: crea una interfaz

Aunque los scripts siempre muestran por defecto un icono en el área de notificación desde donde puedes controlarlos, puede ser de utilidad contar con una interfaz gráfica. Empezaremos por una que llamaremos 'mínima', que aprovecharemos como espacio de pruebas y control.

El funcionamiento sigue una lógica basada en eventos, es decir, las acciones que realices sobre la interfaz desencadenarán funciones asociadas a estos eventos:

```ahk
global scriptActive := true
global mainGui, testEdit, toggleButton

createGui()

createGui() {
    global mainGui, testEdit, toggleButton

    mainGui := Gui(
        "+AlwaysOnTop -Resize +MinimizeBox",
        "Prueba de script PH AHK"
    )

    mainGui.OnEvent("Close", confirmExit)
    mainGui.SetFont("s10", "Segoe UI")

    mainGui.AddText(
        "w500",
        "Escribe en la caja para probar los atajos y abreviaturas."
    )

    testEdit := mainGui.AddEdit(
        "w500 h180 WantTab",
        "Prueba aquí:`r`n`r`ntph`r`nulte.`r`n@n`r`n@p`r`n@t"
    )

    toggleButton := mainGui.AddButton(
        "w500 h35",
        "Desactivar atajos"
    )

    toggleButton.OnEvent("Click", (*) => toggleScript())

    mainGui.Show("AutoSize Center")
}

toggleScript() {
    global scriptActive, toggleButton

    scriptActive := !scriptActive

    if scriptActive {
        Suspend false
        toggleButton.Text := "Desactivar atajos"
    } else {
        Suspend true
        toggleButton.Text := "Activar atajos"
    }
}

confirmExit(guiObj) {
    options := "YesNo Icon? Default2 Owner" guiObj.Hwnd

    response := MsgBox(
        "¿Quieres cerrar la interfaz y salir del script?",
        "Confirmar salida",
        options
    )

    if response = "Yes"
        ExitApp()

    ; Impide que la ventana se cierre si se selecciona "No"
    return true
}
```

{% include figure.html filename="es-or-optimizacion-transcripcion-con-autohotkey-02.jpg" alt="Interfaz gráfica del script de AutoHotkey con una caja de texto para probar atajos y un botón para desactivarlos" caption="Figura 1. Interfaz gráfica de prueba creada con el script." %}

Las dos primeras líneas declaran las variables que usará la interfaz: `scriptActive`, que almacena el estado de los atajos, y `mainGui`, `testEdit` y `toggleButton`, que guardarán sus componentes. La tercera llama a `createGui()`, la función encargada de construirla.

Ten en cuenta que, en la interfaz que hemos construido, las variables se declaran como globales al inicio del script. Aunque la palabra `global` es redundante en ese nivel, se mantiene para hacer explícito su alcance. En cambio, las declaraciones incluidas en `createGui()` y `toggleScript()` son necesarias, pues estas funciones asignan nuevos valores a las variables y, en AHK v2, las funciones trabajan con variables locales de manera predeterminada.

Dentro de `createGui()` se crea la ventana con `mainGui := Gui(...)`, para la que, además, hemos definido que se mantenga por encima de las demás (`+AlwaysOnTop`), que no pueda cambiar de tamaño (`-Resize`) y que pueda minimizarse (`+MinimizeBox`). Asimismo, le asignamos un nombre. Posteriormente, definimos el tipo de letra y tamaño y, a continuación, añadimos un pequeño texto para quien la utilice. Recuerda que para activar la interfaz de usuario solo tienes que ejecutar el script como lo harías normalmente.

Con `testEdit` podemos añadir una caja de texto, que será donde podamos hacer las pruebas que consideremos necesarias antes de trabajar con el script sobre nuestros documentos. En ella definimos el ancho (`w500`), el alto (`h180`) y permitimos el uso del tabulador (`WantTab`) en el campo de texto. Se añaden algunos ejemplos de uso, aunque puedes eliminarlos si así lo prefieres.

Configuramos un botón para activar y desactivar los atajos con `toggleButton` que, al pulsarlo, ejecuta `toggleScript()`, el cual activa o suspende los atajos. Asimismo, hemos configurado la ventana para que ajuste su tamaño al contenido (`AutoSize`) y aparezca centrada en pantalla (`Center`).

En último lugar, hemos vinculado el evento de cierre de la ventana a la función `confirmExit()`, mediante la cual se abrirá un cuadro de diálogo asociado a la ventana principal en el que se preguntará si se quiere finalizar por completo el script o mantenerlo activo. Así evitamos que la interfaz desaparezca mientras el script continúa ejecutándose en el área de notificación.

Te dejamos a continuación una versión final y depurada del script resultante de la lección para que puedas modificarlo como quieras: [`ph_script.ahk`](/assets/optimizacion-transcripcion-con-autohotkey/ph_script.ahk).

## Compilación a un ejecutable

Ya hemos construido un script que cubre buena parte del flujo de trabajo vinculado a la edición digital de textos. Los archivos en formato `.ahk` pueden compartirse con otras personas, pero es necesario que la persona destinataria tenga AHK instalado. Sin embargo, si queremos utilizarlo en otros computadores sin depender de una instalación, puede ser conveniente convertirlo en un archivo ejecutable (`.exe`).

AHK cuenta con un compilador que permite convertir tus scripts `.ahk` a `.exe` llamado `Ahk2Exe`. Lo puedes instalar desde el propio AutoHotkey Dash entrando en la opción **Compile**. De esta manera, podrás ejecutar tu script sin necesidad de instalar AHK en el equipo de destino, ya que se compila como un programa portable. Por tanto, puedes llevarlo en una memoria USB o en un disco duro portátil.

Para hacerlo, abre el compilador `Ahk2Exe`:

{% include figure.html filename="es-or-optimizacion-transcripcion-con-autohotkey-01.jpg" alt="Ventana del compilador Ahk2Exe con campos para seleccionar el archivo fuente, el archivo de destino, el icono personalizado y el botón de convertir a ejecutable" caption="Figura 2. Interfaz de usuario de Ahk2Exe." %}

Una vez allí, busca el script que has creado en la carpeta (`ph_script.ahk`) y deja el resto de opciones predeterminadas, ya que suelen funcionar en la mayoría de computadores Windows. Además, tienes la posibilidad de añadir un icono al `.exe`; recuerda que debe estar en formato `.ico`.

<div class="alert alert-warning">
Los programas generados con <code>Ahk2Exe</code> pueden ser identificados por algunos antivirus como posibles amenazas, puesto que el mismo compilador también es utilizado para empaquetar codigos maliciosos, generando así falsos positivos. Por tanto, te recomendamos que compiles por tu cuenta el <code>.ahk</code> que te enlazamos más arriba.
</div>

## Conclusiones

Como habrás observado hasta ahora, en esta lección solo hemos explorado una pequeña parte de lo que es posible hacer con AHK. Además, nos hemos centrado en algunas de sus funciones más sencillas, pero con este lenguaje podemos hacer mucho más. AHK no solo permite reducir o simplificar tareas repetitivas, sino también construir herramientas mínimas que se adapten a lo que requiere nuestro corpus, sin necesidad de desarrollar una aplicación compleja desde cero.

Por ello, creemos que puede ser un recurso sumamente útil para quienes quieran mejorar su flujo de trabajo paleográfico o de edición sin necesidad de tener conocimientos avanzados de programación. De hecho, puedes ayudarte con inteligencia artificial (IA) generativa para desarrollar tu propio script, partiendo de lo aprendido en esta lección y de la documentación oficial.

Te recomendamos explorar los repositorios de GitHub basados en AHK, ya que permiten imaginar flujos de trabajo mucho más complejos, especialmente aquellos que conectan con interfaces de programación de aplicaciones (API), herramientas de OCR o modelos de lenguaje de gran tamaño (LLM).

Nuestra recomendación final es que programes y hagas pruebas de forma constante. De esa manera, podrás ampliar y mejorar tu script a medida que trabajes con tus propios materiales. Como has visto, AHK ofrece múltiples posibilidades y esa flexibilidad es una gran ventaja para quienes trabajamos en humanidades digitales: nuestras necesidades son diversas, nuestros corpus presentan problemas distintos y puede que lo que funcione para ti no lo haga para otra persona.

## Referencias

- Campos Leza, Fernando. "Introducción a AutoHotkey para traductores." _La linterna del traductor_, 4 de abril de 2017. [https://lalinternadeltraductor.org/n14/autohotkey.html](https://perma.cc/SN33-QREV).
- Gray, Steve, Chris Mallett, AutoIt Team, et al. AutoHotkey (versión 2.0.29). GNU General Public License. 2026. [https://github.com/AutoHotkey/AutoHotkey](https://perma.cc/A486-KKRP).
- Gray, Steve, Chris Mallett, AutoIt Team, et al. "Hotkeys - Definition & Usage AutoHotkey v2." AutoHotkey v2 Documentation. Consultado el 6 de octubre de 2026. [https://www.autohotkey.com/docs/v2/Hotkeys.htm](https://perma.cc/6BDV-7S92).
- Instituto de Investigaciones Filológicas, Universidad Nacional Autónoma de México. "Diccionario de abreviaturas novohispanas Ak’ab Ts’ib." Última actualización el 2 de septiembre de 2024. [https://www.iifilologicas.unam.mx/dicabenovo/](https://perma.cc/382K-ZLX8).
- Río Riande, Gimena del. "Humanidades Digitales o las Humanidades en la intersección de lo digital, lo público, lo mínimo y lo abierto." _Publicaciones de la Asociación Argentina de Humanidades Digitales_ 3 (2022): e038. [https://doi.org/10.24215/27187470e038](https://doi.org/10.24215/27187470e038).
- Río Riande, Gimena del, Gabriel Calarco, Joanna Crow, Roy Youdale, y Patience Schell. "Minimal Computing 101." _Sobre Minimal Computing_. 8 de agosto de 2025. [https://hdlab.space/minimalbook/sobre_minimalcomputing.html](https://perma.cc/8KNV-QVNH).
- TEI Consortium. _The TEI Guidelines_. Versión 4.11.0. 2026. [https://tei-c.org/Vault/P5/4.11.0/doc/tei-p5-doc/es/html/index.html](https://perma.cc/S7KD-THLQ).
- tidbit. "AutoHotkey Beginner Tutorial." AutoHotkey v2 Documentation. Consultado el 6 de octubre de 2026. [https://www.autohotkey.com/docs/v2/Tutorial.htm](https://perma.cc/8GN2-TTZH).

## Notas

[^software]: Gray, Steve, Chris Mallett, AutoIt Team, et al. _AutoHotkey_ (versión 2.0.29) [Software Release]. GNU General Public License. 2026. SWHID: [swh:1:rel:a69fa2f57fae22591b403d829042f74195143eb7](https://archive.softwareheritage.org/swh:1:rel:a69fa2f57fae22591b403d829042f74195143eb7).
[^1]: El texto de esta lección ha sido revisado con herramientas de IA generativa, en concreto, ChatGPT (modelo 5.6 Sol). Quiero agradecer a las revisoras Inmaculada Asensio y Alexandra Wingate sus valiosas aportaciones, así como a Nicolás Vaughan por su exhaustivo trabajo de revisión y su ayuda en la preparación de la lección. Finalmente, agradezco al equipo editorial de _Programming Historian en español_ por el acompañamiento en el proceso y, en particular, a Anisa Hawes y a Jennifer Isasi.
[^2]: El tipo de letra no es la única barrera a la que nos enfrentamos desde la investigación: las digitalizaciones de los manuscritos no siempre son lo suficientemente fieles para poder aplicar estas herramientas que, además, en algunos casos, son de pago o están sujetas a límites de uso. Las alternativas de código abierto y gratuitas, por su parte, requieren ciertos conocimientos técnicos superiores a los necesarios para utilizar la herramienta aquí propuesta.
[^3]: Fernando Campos Leza, "Introducción a AutoHotkey."
[^4]: Gimena del Río Riande, "Humanidades Digitales"; Gimena del Río Riande et al., "Minimal Computing 101."
[^5]: Enlazamos a Wikipedia en inglés por la ausencia de una fuente equivalente en español. La compatibilidad está garantizada en computadores con sistema operativo Windows 7 o superior. Aunque no se aborda en esta lección, en Linux existe [AutoKey](https://perma.cc/A486-KKRP), una herramienta independiente de automatización de escritorio con funciones similares. Está diseñada para entornos X11 y presenta problemas de compatibilidad cuando se utiliza Wayland en lugar de Xorg. Algo similar ocurre con implementaciones como [AHK_X11](https://perma.cc/3WS6-JREW). En macOS, una alternativa multiplataforma es [Espanso](https://perma.cc/7PYE-FAAD), aunque su funcionamiento difiere del de AHK y no reproduce todas las funciones utilizadas en esta lección. Agradezco a Alexandra Wingate por esta valiosa aportación.
[^6]: Puedes acceder al listado detallado de cambios aquí: [https://www.autohotkey.com/docs/v2/v2-changes.htm](https://perma.cc/FR3M-NQFS). También encontrarás el enlace a un convertidor de scripts versión 1 a 2.
[^7]: TEI Consortium, _The TEI Guidelines_, [https://tei-c.org/release/doc/tei-p5-doc/es/html/ref-gap.html](https://perma.cc/Z8CS-FKY8). Traducción basada en la original y regularizada por el autor.
[^8]: TEI Consortium, _The TEI Guidelines_, [https://tei-c.org/release/doc/tei-p5-doc/es/html/ref-supplied.html](https://perma.cc/P8ZG-APEY). Traducción basada en la original y regularizada por el autor.
[^9]: TEI Consortium, _The TEI Guidelines_, [https://tei-c.org/release/doc/tei-p5-doc/es/html/ref-ex.html](https://perma.cc/R2P4-T9TB). Véase un ejemplo de su uso en [https://tei-c.org/release/doc/tei-p5-doc/es/html/CO.html#COEDADD](https://perma.cc/M85C-R2D9).
[^10]: Este fragmento corresponde a una estructura condicional (_if statement_, en inglés). La instrucción `if` permite comprobar si una condición se cumple; `else if` verifica una segunda condición cuando la primera no se cumple; `else`, por su parte, indica lo que debe ocurrir cuando no se cumple ninguna de las condiciones anteriores.
