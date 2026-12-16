---
title: "Visualización de juicios de aceptabilidad con tidyplots y ggplot2: gráficos rápidos e interpretables para la adquisición de segundas lenguas"
slug: visualizacion-juicios-aceptabilidad-tidyplots-ggplot2
layout: lesson
collection: lessons
date: 2026-12-17
authors:
- Zuzana Nadova
reviewers:
- Ignacio Rodríguez Sánchez
- Romi Román
editors:
- Jennifer Isasi
review-ticket: https://github.com/programminghistorian/ph-submissions/issues/711
difficulty: 2
activity: presenting
topics: [r, data-visualization]
abstract: Esta lección muestra cómo utilizar los paquetes `tidyplots` y `ggplot2` de R para visualizar de forma clara y reproducible datos lingüísticos recogidos mediante tareas de juicios de aceptabilidad, habituales en la investigación sobre la adquisición de segundas lenguas. La lección muestra a los lectores, paso a paso, cómo crear diagramas de dispersión, gráficos de barras, diagramas de caja, gráficos de violín y gráficos facetados con `tidyplots`, ejemplifica casos de visualización de datos en los que conviene complementar `tidyplots` con `ggplot2` y ofrece un ejemplo de análisis de juicios de aceptabilidad mediante modelos mixtos de enlace acumulativo.
avatar_alt: An engraved illustration of a violin with its bow resting diagonally behind it.
doi: 10.46430/phes0073
---

<div class="alert alert-info">
  <h3>Contexto técnico de esta lección</h3>
  <p><em>Este recuadro ofrece una visión general del contexto técnico de esta lección: el software y los datos que utiliza, el hardware y los servicios que requiere, así como los sistemas operativos en los que se ha probado.</em></p>
  <dl>
    <dt><b>Entornos informáticos compatibles:</b></dt>
    <dd>Mac.</dd>
    <dt><b>Compatibilidad probada:</b></dt>
    <dd>macOS Ventura (versión 13).</dd>
    <dt><b>Requisitos de hardware o recursos:</b></dt>
    <dd>4–8 GB de RAM, ~300 de MB libres en disco.</dd>
    <dt><b>Software y dependencias:</b></dt>
    <dd markdown="span">R 4.5.3, RStudio 2026.01.1+403, tidyverse 2.0.0, tidyplots 0.3.1[^software1], ggplot2 versión 4.0.1[^software2], ordinal 2023.12-4.</dd>
    <dt><b>Datos:</b></dt>
    <dd markdown="span">CSV recogidos por la autora[^data], disponible en GitHub.</dd>
    <dt><b>Servicios externos:</b></dt>
    <dd>Ninguno.</dd>
    <dt><b>Última prueba:</b></dt>
    <dd>Durante la revisión por pares, en noviembre de 2026.</dd>
  </dl>
</div>

{% include toc.html %}

## Introducción y motivación

La adquisición de segundas lenguas (ASL) es un campo de investigación en el que los investigadores recogen con frecuencia datos en forma de tareas de [juicios de aceptabilidad](https://perma.cc/QVC9-BW3V) en las cuales los aprendientes de una segunda lengua (L2) y los hablantes nativos evalúan distintos tipos de estímulos lingüísticos, dependiendo del objetivo del experimento (es decir, según qué fenómeno lingüístico se está poniendo a prueba). Los estímulos evaluados pueden ser oraciones aisladas, continuaciones de oración, pares mínimos, mini-discursos, diálogos, estímulos audiovisuales (por ejemplo, vídeos cortos y frases que describen las escenas). A su vez, los participantes evalúan su aceptabilidad gramatical, naturalidad, coherencia discursiva, plausibilidad semántica, interpretabilidad en contexto o adecuación pragmática. Estos datos son ricos en información, pero también muy complejos porque presentan distribuciones asimétricas, alta variabilidad entre participantes e interacciones entre múltiples variables lingüísticas e individuales. Visualizarlos de forma clara y reproducible es, por tanto, un paso esencial antes de cualquier análisis estadístico. 

### ¿Por qué visualizar juicios de aceptabilidad?

Uno de los tipos de juicios de aceptabilidad más utilizado en ASL consiste en presentar a los participantes una serie de estímulos lingüísticos y pedirles que evalúen su aceptabilidad mediante una [escala de Likert](https://perma.cc/4BB7-SWES) con un número finito de puntos ordenados (por ejemplo, del 1 al 7), cuyos extremos están etiquetados para indicar los números mínimo y máximo de aceptabilidad. 
Para ilustrar este tipo de tarea, considera un estudio sobre la variación dialectal en la concordancia temporal del subjuntivo en subordinadas sustantivas. En este diseño se manipula el tiempo verbal de la subordinada en relación con el tiempo verbal de la oración principal. Las condiciones con tiempos concordantes (*Quiero que venga*, *Quería que viniera*) se contrastan con una condición no concordante (*Quería que venga*), con el objetivo de determinar si los hablantes de español rioplatense y los hablantes de español peninsular aceptan la falta de concordancia temporal. Otro ejemplo es el estudio realizado por Arechabaleta Regulez y Montrul (2023) con dos grupos de hablantes residentes en Estados Unidos: hablantes de herencia del español mexicano y aprendientes de español como segunda lengua (L2) cuya primera lengua era el inglés. Los participantes leían oraciones que variaban en dos aspectos: la animacidad del objeto directo y la presencia de marcador diferencial de objeto  (MDO, la preposición *a*). Con un objeto animado, por ejemplo, veían *El niño acusó al señor de las gafas azules* (con MDO) y *Diego acogió el estudiante de intercambio* (sin MDO, agramatical en la mayoría de las variedades, pero documentado en el español de herencia). Con un objeto inanimado, veían *La actriz dibujó el carro de sus sueños* (sin MDO) y *El joven apreció al esfuerzo económico por parte de sus padres* (con MDO, una extensión no estándar que algunos hablantes del español de México aceptan). Los participantes valoraban cada oración según su intuición, sin que se les explicara la regla. Algunos estudios también han utilizado juicios de aceptabilidad para investigar la adquisición de una L2 en aprendientes jóvenes (alumnado de primaria y secundaria) en relación con una diferencia individual específica, como la edad de primera exposición a la L2 (García Mayo, 2003) o el tipo de instrucción: clases de inglés como lengua extranjera frente a aprendizaje integrado de contenidos y lenguas extranjeras (AICLE) (Toquero Unanue y García Mayo, 2025).

Estos ejemplos muestran que los juicios de aceptabilidad permiten identificar diferencias entre grupos, condiciones experimentales y participantes con distintas características o experiencias de aprendizaje. Sin embargo, las tablas de medias y otras medidas de tendencia central no permiten apreciar plenamente la variabilidad ni la forma de la distribución de las respuestas. Las representaciones gráficas complementan esta información y facilitan la exploración de los datos. Por ejemplo, un gráfico de violín muestra simultáneamente la distribución, la densidad y la dispersión de los juicios de aceptabilidad, mientras que un diagrama de dispersión facilita la exploración de la relación entre los juicios y variables continuas, como los años de aprendizaje y la exposición a la L2. 

### Características de los juicios de aceptabilidad en ASL

Los juicios de aceptabilidad presentan varias características que condicionan su visualización:

- Naturaleza ordinal: las respuestas son categorías ordenadas (1, 2, 3, 4, 5, 6, 7), no distancias iguales entre valores continuos. 
- Variabilidad interindividual elevada: los aprendientes con el mismo nivel de competencia pueden diferir considerablemente en sus juicios. 
- Estructura de medidas repetidas: cada participante evalúa múltiples ítems, lo que crea dependencia en los datos. 
- Diferencias individuales relevantes: variables como la edad de adquisición, los años de aprendizaje o el tipo de instrucción recibida (por ejemplo, clases de español como lengua extranjera (ELE) versus instrucción bilingüe) modulan los juicios.

### Objetivos de la lección
Esta lección tiene los siguientes objetivos:   
(1) Demostrar cómo se pueden visualizar los datos lingüísticos (recogidos mediante una prueba de juicios de aceptabilidad) con el paquete `tidyplots` y en qué situaciones conviene complementar `tidyplots` con el paquete `ggplot2`.  
(2) Ilustrar cómo se pueden crear diagramas de dispersión, gráficos de barras y gráficos de violín con el paquete `tidyplots`. 
(3) Mostrar cómo personalizar colores, etiquetas y temas de los gráficos y cómo crear gráficos facetados.  
(4) Ejemplificar cómo analizar dichos datos mediante modelos lineales mixtos de enlace acumulativo.  

### Panorama de herramientas: `tidyplots` frente a `ggplot2` 

Esta lección utiliza dos herramientas complementarias:

`tidyplots` es un paquete de R construido sobre `ggplot2` que proporciona una interfaz simplificada y encadenable mediante el operador `|>`. Está diseñado para generar rápidamente gráficos de alta calidad con poco código, lo que lo hace especialmente útil en la fase exploratoria del análisis. Sus funciones cubren los tipos de gráficos más habituales en ciencias sociales y lingüística experimental: gráficos de violín, gráficos de barras con barras de error, diagramas de caja y gráficos de dispersión.  

`ggplot2` es el sistema de visualización de referencia en R, basado en la [gramática de gráficos](https://perma.cc/26U2-6WBQ). Ofrece un control total sobre cada elemento del gráfico, lo que lo hace indispensable para publicaciones, para tipos de gráficos no disponibles en `tidyplots` (como la matriz de gráficos de dispersión) y para personalizaciones avanzadas. Si quieres aprender más sobre las ventajas de utilizar `ggplot2`, puedes consultar la sección [Ventajas de ggplot2](/es/lecciones/datos-urbanos-demograficos-r-ggplot2#ventajas-de-ggplot2) traducción por de la lección [Visualizando datos urbanos y demográficos en R con ggplot2](/es/lecciones/datos-urbanos-demograficos-r-ggplot2) de Igor Sosa Mayor y Nabeel Siddiqui. 

### Más allá del caso de estudio: otros contextos de aplicación

Aunque esta lección utiliza juicios de aceptabilidad gramatical como hilo conductor, las técnicas de visualización y el marco estadístico que se presentan también pueden aplicarse a otro tipo de diseños experimentales que recojan respuestas en [escala ordinal](https://perma.cc/PR5F-EW5W) o continua con estructura de medidas repetidas. Los siguientes ejemplos ilustran esta transferibilidad.

1. Otros usos de los juicios de aceptabilidad en lingüística. Las tareas de juicios de aceptabilidad se emplean ampliamente más allá de la morfología verbal. En sociolingüística, se usan para evaluar la aceptabilidad de variantes dialectales o de contacto, por ejemplo, construcciones de español en contacto con el inglés entre hablantes de herencia en EE. UU. (Arechabaleta Regulez y Montrul, 2023), y las visualizaciones por grupo etario, de género o generacional (Gondra, 2021) siguen exactamente la misma lógica que la comparación nativos/aprendientes de esta lección. En pragmática experimental, se emplean para valorar la adecuación de actos de habla (peticiones, rechazos, disculpas) en diferentes contextos culturales o interlingüísticos (Leimkuhler, 2025). En fonología, se recogen juicios de naturalidad sobre secuencias de sonidos o sobre el acento de hablantes no nativos.

2. Cuestionarios con escala Likert en educación y psicología. Cualquier instrumento que pida a los participantes valorar su acuerdo, satisfacción o frecuencia en una escala de varios puntos genera datos estructuralmente parecidos a los de esta lección. Por ejemplo: encuestas sobre motivación para el aprendizaje de lenguas (una escala del 1 al 5 sobre el grado de acuerdo con afirmaciones como "Estudio español porque me gusta su cultura"), cuestionarios de autoevaluación de competencia, o escalas de actitud lingüística hacia variedades del español (Badiola et al., 2018). En todos estos casos, los gráficos de violín y los modelos de enlace acumulativo mixto son igualmente apropiados.

3. Tareas de tiempo de reacción y lectura. En psicolingüística experimental, los tiempos de lectura palabra por palabra (Alkain Arizmendi, García Mayo y Polyanskaya, 2026) o los tiempos de reacción en tareas de decisión léxica (González Alonso, Villegas y García Mayo, 2016) son variables continuas con estructura de medidas repetidas (cada participante responde a múltiples estímulos). Aunque en ese caso los datos no son ordinales, por lo cual se usaría un modelo lineal mixto en lugar de un modelo mixto de enlace acumulativo (CLMM, Cumulative Link Mixed Model), las estrategias de visualización con `tidyplots` y `ggplot2` que se presentan en esta lección se aplican directamente: gráficos de violín por condición, dispersión entre variables individuales y tiempos medios, y facetas por grupo.

4. Estudios de producción y corpus. En análisis de corpus o estudios de producción oral o escrita (Vyatkina, Hirschmann y Golcher, 2015), es habitual contar frecuencias de uso de una construcción gramatical por participante o por texto, o asignar puntuaciones de corrección a producciones de aprendientes. Estos datos, que representan frecuencias por condición o puntuaciones por rasgo analizado, pueden visualizarse y analizarse con los mismos modelos mixtos que se describen en la sección de análisis estadístico.

En todos estos contextos, la pregunta de investigación es la misma: ¿cómo varía la respuesta en función de las condiciones experimentales y de las características individuales de los participantes, teniendo en cuenta que cada participante contribuye con múltiples observaciones? Es precisamente esa pregunta la que los modelos mixtos están diseñados para responder.

---

## Estudio de caso integrador: descripción del estudio y del conjunto de datos

Para ilustrar la visualización y el análisis de datos, utilizarás un conjunto de datos del campo de ASL. Este conjunto de datos proviene de un estudio sobre la aceptabilidad de la alternancia aspectual pretérito perfecto simple (PPS) y pretérito perfecto compuesto (PPC) en interacción con modificadores adverbiales de distancia temporal en español como L2. Los participantes son 60 aprendientes eslovacos de español de nivel avanzado y 20 hablantes nativos de español peninsular. Todos evaluaron en una escala Likert de 7 puntos la aceptabilidad de 18 pares de oraciones que combinaban dos tiempos verbales: el PPS (*canté*) y el PPC (*he cantado*) con tres tipos de modificadores temporales: los modificadores temporales que aluden a anterioridad inmediata (por ejemplo, *hace un rato/hace dos horas/hace unas horas*), los modificadores temporales que aluden a anterioridad más lejana (por ejemplo, *hace dos meses/hace unos meses/hace tres semanas*) y los modificadores temporales que aluden al momento no terminado (por ejemplo, *hoy/esta mañana/esta semana*). El experimento se diseñó con la plataforma [L-rex](https://perma.cc/G5H4-7UYX) y los datos se recogieron en línea. Los participantes accedieron a la tarea mediante un enlace y, tras leer y aceptar el consentimiento informado, leyeron en la pantalla 54 oraciones, de las cuales 18 eran experimentales y 36 distractores. Las oraciones se presentaron en orden aleatorio, de modo que solo una oración era visible en la pantalla a la vez. La tarea no fue temporizada y los participantes valoraron la aceptabilidad de cada oración en una escala Likert de siete puntos (1 = completamente inaceptable, 7 = completamente aceptable). Dentro del grupo de los aprendientes, las diferencias individuales de interés son:
- `instruction`: instrucción bilingüe versus clases de ELE (variable categórica nominal)
- `aoa` (age of acquisition): edad de adquisición del español (variable continua)
- `years_learning`: años de aprendizaje de español (variable continua)

El conjunto de datos contiene las siguientes variables:

| Variable | Tipo | Descripción |
|---|---|---|
| `participant_id` | carácter | Identificador del participante (`N01`–`N20` nativos; `L01`–`L60` aprendientes) |
| `group` | factor | Grupo: `native` (nativo) o `learner` (aprendiente) |
| `l1` | carácter | Lengua materna (`Spanish` o `Slovak`) |
| `instruction` | factor | Instrucción: `bilingual` (bilingüe) o `ELE` (español como lengua extranjera) (vacío para nativos) |
| `aoa` | numérica | Edad de adquisición del español en años (solo aprendientes; rango: 7–18) |
| `years_learning` | numérica | Años de aprendizaje del español (solo aprendientes; rango: 3–14) |
| `item_id` | carácter | Identificador del ítem (`item_01`–`item_18`) |
| `tense` | factor | Tiempo verbal: `PPS` (pretérito perfecto simple) o `PPC` (pretérito perfecto compuesto) |
| `adverb_type` | factor | Tipo de modificador adverbial: `anterioridad_inmediata`; `momento_no_terminado`; `anterioridad_lejana` |
| `adverb_example` | carácter | Ejemplo del modificador (*hace un rato/hace dos horas/hace unas horas*; *hoy/esta mañana/esta semana*; *hace dos meses/hace unos meses/hace tres semanas*) |
| `rating` | numérica | Juicio de aceptabilidad (1–7) |

### Preparación del entorno y carga de datos

El primer paso es instalar y cargar los paquetes necesarios. Si es la primera vez que los usas, instálalos con `install.packages()`:

```r
install.packages(c("tidyverse", "tidyplots", "ordinal", "emmeans"))
```

A continuación, carga los paquetes:

```r
library(tidyverse)
library(tidyplots)
```
Para poder seguir esta lección, descarga el archivo [datos_aceptabilidad.csv](/assets/visualizacion-juicios-aceptabilidad-tidyplots-ggplot2/datos_aceptabilidad.csv), y guárdalo en tu ordenador. Después, establece el directorio de trabajo (indicándole a R en qué carpeta del ordenador está guardado el archivo) y guárdalo con el nombre `datos`:   

```r
setwd("/Users/zuzana/Documents") 
datos <- read_csv("datos_aceptabilidad.csv") 
```

También puedes revisar la estructura del conjunto de datos con la función `glimpse` antes de continuar:

```r
glimpse(datos)
```

Si las variables `group`, `instruction`, `tense` y `adverb_type` aparecen como tipo `character`, conviértelas a `factor`:

```r
datos <- datos |>
  mutate(across(c(group, instruction, tense, adverb_type), as.factor))
```

### Cálculo de puntuaciones medias por condición

Para muchos gráficos es útil contar con un resumen por condición. Lo calcularás utilizando el paquete `dplyr` de R:

```r
resumen <- datos |>
  group_by(group, tense, adverb_type) |>
  summarise(
    media = mean(rating, na.rm = TRUE),
    ee    = sd(rating, na.rm = TRUE) / sqrt(n()),
    .groups = "drop"
  )
  resumen
```
Puedes encontrar más información sobre el paquete `dplyr` en la sección [¿Qué es dplyr?](/es/lecciones/administracion-de-datos-en-r#qué-es-dplyr) de la lección de Nabeel Siddiqui titulada [Administración de datos en R](/es/lecciones/administracion-de-datos-en-r).

## Gráficos rápidos con `tidyplots` 

### Filosofía de `tidyplots` 

Aunque `ggplot2` es la opción estándar para la visualización de datos, el paquete `tidyplots`, desarrollado por Jan Broder Engler (2025), representa una excelente opción para visualizar los datos en ASL debido a su facilidad de uso y su estilo limpio y orientado a publicaciones científicas. `tidyplots` es especialmente apropiado tanto para los estudiantes como para los investigadores en ASL debido a su código más conciso, su gramática simplificada y su curva de aprendizaje más baja en comparación con `ggplot2`. 
En [la página oficial de tidyplots](https://perma.cc/TJV7-DA3W) se encuentran tres artículos que resumen la guía completa para crear y personalizar gráficos con este paquete (solo disponible en inglés): [Visualizing data](https://perma.cc/3KYT-4GAC), [Advanced plotting](https://perma.cc/4Q7B-EDXR) y [Color schemes](https://perma.cc/9FTX-XXLP).[^1]  

La estructura básica de `tidyplots` es:

```r
datos |>
  tidyplot(x = variable_x, y = variable_y, color = variable_grupo) |>
  add_[tipo_de_gráfico]() +
  adjust_[aspecto]()
```
Esta estructura sigue una lógica de capas encadenadas mediante el operador pipe `|>`. Primero se pasa el conjunto de datos (`datos`) a la función `tidyplot()`, donde se especifican las variables que corresponden a cada eje y al color. A continuación, se añade el tipo de gráfico deseado con una función `add_*()`, por ejemplo, `add_violin()`, `add_boxplot()`, etc. Finalmente, se pueden modificar aspectos visuales o etiquetas mediante funciones `adjust_*()`, por ejemplo, `adjust_title()`, `adjust_x_axis_title()`, `adjust_legend_title()`, etc. Cada línea construye sobre la anterior, lo que hace que el código sea fácil de leer y modificar.

### Gráficos de violín con `tidyplots` 

Para aplicar esta estructura básica a nuestro estudio de caso, puedes empezar con un simple [gráfico de violín](https://perma.cc/DSK6-V8DG ) para visualizar la distribución de juicios de los dos tiempos verbales entre los dos grupos de participantes según su lengua materna (L1): 

```r
violinchart00 <- datos |>
    tidyplot(x = l1, y = rating, color = tense) |> 
    add_violin(draw_quantiles = 0.5) |> 
    adjust_title("Distribución de juicios por L1 y tiempo verbal") |>
    adjust_x_axis_title("L1") |>
    adjust_y_axis(limits = c(1, 7), breaks = 1:7)
violinchart00 
```    
Puedes guardar el gráfico con la función `ggsave("violinchart00.png", plot = violinchart00)`. Los gráficos se guardan en tu directorio de trabajo. 
    
El resultado es el gráfico en la Figura 1, que revela una tendencia interesante con respecto a la interacción entre la L1 y el tiempo verbal. Los hablantes nativos muestran una preferencia más clara por el PPS sobre el PPC (media ≈  5.5 para el PPS, media ≈ 4 para el PPC), mientras que los juicios del PPC y el PPS de los aprendientes muestran una distribución diferente (media ≈  4 para el PPS, media ≈  5 para el PPC).

{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-01.png" alt="La Figura 1 es un gráfico de violín que muestra la distribución completa de los juicios de aceptabilidad (escala 1-7) para dos grupos de L1 (eslovaco y español) y dos tiempos verbales (PPC y PPS), con una línea horizontal marcando la mediana de cada distribución. En el grupo de L1 eslovaco, ambas distribuciones son similares y bastante amplias, con medianas cercanas (PPC: 5; PPS: 4). En el grupo de L1 español, la distribución de PPC es más dispersa con mediana más baja (4), mientras que la de PPS se concentra más hacia valores altos con mediana más alta (5.5). En general, ambos grupos muestran una alta dispersión de juicios a lo largo de casi toda la escala, sin una preferencia extrema y clara por un solo valor." caption="Figura 1. Distribución de los juicios de aceptabilidad según la L1 (eslovaco versus español) y el tiempo verbal (PPC versus PPS). Las líneas horizontales dentro de cada violín indican la mediana." %}
   
Sin embargo, para visualizar nuestro conjunto de datos, te harán falta gráficos más detallados. Específicamente, necesitarás visualizar la distribución de las combinaciones de los dos tiempos verbales con los tres tipos de modificadores adverbiales según la L1 de los participantes. Esto se puede lograr mediante un gráfico de violín facetado (es decir, dos gráficos idénticos para los dos subconjuntos del mismo conjunto de datos), dividido según la variable L1 mediante la función `split_plot()`.

```r
violinchart01 <- datos |>
  tidyplot(x = tense, y = rating, color = adverb_type) |>
  add_violin() |>
  add_mean_dot() |>
  adjust_x_axis_title("Tiempo verbal") |>
  adjust_y_axis_title("Juicio de aceptabilidad (1–7)") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7) |>
  adjust_colors(c("#1B7837", "#762A83", "#808080")) |>
  adjust_title("Los juicios según el tiempo verbal y el modificador adverbial: Hablantes nativos versus aprendientes de español") |>
  split_plot(by = l1)  
violinchart01  
```
La función `add_violin()` dibuja el violín; `add_mean_dot()` superpone el punto de la media, y `split_plot()` divide el gráfico en dos paneles separados. Con `adjust_colors()` asignarás colores a los tres tipos de adverbios: `#1B7837`, verde, para anterioridad inmediata; `#808080`, gris, para anterioridad lejana, y `#762A83`, morado, para momento no terminado. [^2]  

{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-02.png" alt="La Figura 2 es un diagrama de violín con dos paneles que muestra la distribución completa de los juicios de aceptabilidad (escala 1-7) según el tiempo verbal (PPC, PPS) y el tipo de modificador adverbial (anterioridad inmediata, anterioridad lejana, momento no terminado), con un punto marcando la media de cada distribución. En el panel de los aprendientes, las distribuciones son amplias y se superponen considerablemente entre los tres tipos de modificador, tanto en PPC como en PPS, indicando poca diferenciación clara entre condiciones. En el panel de los nativos, en cambio, las distribuciones son más estrechas y polarizadas: en PPC, anterioridad lejana se concentra en valores bajos (1-2) y momento no terminado en valores altos (5-7); en PPS, este patrón se invierte, con anterioridad inmediata y anterioridad lejana concentrados en valores altos (5-7) y momento no terminado más disperso hacia valores bajos y medios." caption="Figura 2. Gráfico de violín que muestra la distribución de los juicios de aceptabilidad según el tiempo verbal (PPC vs. PPS) y el tipo de modificador adverbial, comparando hablantes nativos (Spanish) y aprendientes (Slovak). Los puntos indican la media de cada distribución." %}

Este gráfico revela patrones más detallados con respecto a la interacción entre el tiempo verbal, el tipo de modificador adverbial y la L1: los hablantes nativos concentran sus juicios de los adverbios de momento no terminado en los valores altos con el PPC (media ≈ 6.1) y en los valores bajos con el PPS (media ≈ 2.6), mientras que sus juicios de los adverbios de anterioridad lejana son bajos con el PPC (media ≈ 1.8) y altos con el PPS (media ≈ 5.8). Los adverbios de anterioridad inmediata son aceptados por este grupo más con el PPS que con el PPC (media ≈ 5.8 versus 3.6). La valoración alta del PPS con estos adverbios (media ≈ 5.8) se puede explicar por el hecho de que dos de los tres adverbios seleccionados (*hace dos horas* y *hace unas horas*, versus *hace un rato*), aunque aluden a un intervalo temporal más reciente que los adverbios de anterioridad lejana (*hace dos meses*, *hace unos meses*, *hace una semana*), fijan de manera precisa un punto temporal cerrado y así podrían reforzar la lectura de intervalo clausurado que favorece el PPS.  
Los aprendientes muestran más variabilidad en sus juicios (con ambos tiempos verbales, las medias de los tres adverbios están entre 3.4 y 5.5), posiblemente porque en su L1 no se conceptualiza esta distinción aspectual de la misma manera: los conceptos semánticos relacionados con el PPC y el PPS en español se expresan a través de un solo tiempo verbal en eslovaco (el tiempo pasado simple). 

`tidyplots` te permite dividir el gráfico por dos variables a la vez. Por ejemplo, para mostrar el efecto del tiempo verbal (la variable `tense`) y del tipo de instrucción bilingüe versus ELE (la variable `instruction`), puedes crear otro gráfico de violín facetado, esta vez incorporando las funciones `filter(group == "learner")` y `split_plot(by = instruction)`. Con la primera función filtras las filas del *dataframe* antes de pasarlas a `tidyplots` para que el gráfico solo incluya los datos donde la variable `group` tiene el valor `learner`, mientras que con la segunda dividides el gráfico en dos paneles según el tipo de instrucción recibida.

```r
violinchart02 <- datos |>
  filter(group == "learner") |>
  tidyplot(x = tense, y = rating, color = adverb_type) |>
  add_violin() |>
  add_mean_dot() |>
  adjust_x_axis_title("Tiempo verbal") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7) |>
  adjust_y_axis_title("Juicio de aceptabilidad (1–7)") |>
  adjust_colors(c("#1B7837", "#762A83", "#808080")) |>
  adjust_title("Los juicios según el tiempo verbal y el modificador adverbial: Instrucción bilingüe vs. ELE") |>
  split_plot(by = instruction)
violinchart02
```
{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-03.png" alt="La Figura 3 es un gráfico de violín con dos paneles (bilingüe y ELE) que muestra la distribución completa de los juicios de aceptabilidad (escala 1-7) según el tiempo verbal (PPC, PPS) y el tipo de modificador adverbial (anterioridad inmediata, anterioridad lejana, momento no terminado), con un punto marcando la media de cada distribución. Los dos paneles muestran patrones muy similares entre sí: en ambos grupos, anterioridad inmediata tiene la media más alta en PPC (~5.4-5.6) y baja notablemente en PPS (~3.2-3.5), mientras que anterioridad lejana y momento no terminado se mantienen en valores intermedios en ambos tiempos verbales, con distribuciones amplias y bastante solapadas entre los tres tipos de modificador." caption="Figura 3. Gráfico de violín que muestra la distribución de los juicios de aceptabilidad según el tiempo verbal (PPC versus PPS) y el tipo de modificador adverbial (anterioridad inmediata, anterioridad lejana, momento no terminado), comparando aprendientes con instrucción bilingüe y con instrucción ELE. Los puntos indican la media de cada distribución." %}

Este gráfico responde directamente a una pregunta de investigación interesante: ¿difieren los juicios de los aprendientes con instrucción bilingüe y los que recibieron clases de ELE? Como se puede observar en el gráfico, parece que los juicios de ambos grupos son comparables y no cambian mucho con el tipo de instrucción. El gráfico indica que ambos grupos prefieren los adverbios de anterioridad inmediata con el PPC (media grupo bilingüe ≈  5.6, media grupo ELE ≈ 5.4), y los adverbios de anterioridad lejana con el PPS (media grupo bilingüe ≈ 4.4, media grupo ELE ≈ 4.6) y los de momento no terminado con el PPC (media grupo bilingüe ≈ 4.3, media grupo ELE ≈  4.4). Las similitudes en los juicios de los dos grupos se podrían atribuir al contexto geográfico (aunque uno de los grupos recibía clases de ELE y el otro tenía algunas de sus asignaturas impartidas en español, ambos grupos estudiaron español en su país de origen con profesores eslovacos y con poca exposición al español fuera del aula).
 
### Diagramas de caja y de líneas con `tidyplots`

Un tipo de gráfico que puedes utilizar para comparar las medias de los juicios entre condiciones e identificar valores extremos es el [diagrama de caja](https://perma.cc/6T58-KTCR) con barras de error que representan el error estándar de la media.

```r
boxplot01 <- datos |>
  tidyplot(x = adverb_type, y = rating, color = l1) |>
  add_boxplot() |>
  adjust_x_axis(rotate_labels = TRUE) |>
  adjust_x_axis_title("Tipo de modificador adverbial") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7) |>
  adjust_y_axis_title("Juicio de aceptabilidad (1–7)") |>
  adjust_title("Juicios de aceptabilidad por grupo y modificador adverbial: PPC versus PPS") |>
  adjust_legend_title("L1") |>
  split_plot(by = tense)
boxplot01
```
Este gráfico confirma que los nativos tienden a mostrar una distinción más marcada entre el PPS y el PPC según el tipo de adverbio, lo que sugiere mayor sensibilidad gramatical. Los aprendientes de español muestran distribuciones más uniformes entre estas condiciones. En ambos grupos, puedes observar algunos valores atípicos, sobre todo con el PPC. 
Para añadir una raya de la media o un punto de la media al diagrama de caja, puedes insertar la función `add_mean_dash() |>` o `add_mean_dot() |>` después de la función `add_boxplot() |>`.

{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-04.png" alt="La Figura 4 es un diagrama de cajas con dos paneles (PPC y PPS) que muestra la distribución de los juicios de aceptabilidad (escala 1-7) según el tipo de modificador adverbial (anterioridad inmediata, anterioridad lejana, momento no terminado) y la lengua materna (eslovaco, español), con la mediana marcada dentro de cada caja y los valores atípicos como puntos. En PPC, el grupo español tiene medianas más bajas que el eslovaco en anterioridad inmediata (3 vs. 6) y anterioridad lejana (2 vs. 4), pero una mediana más alta en momento no terminado (6-7 vs. 4). En PPS, este patrón se invierte: el grupo español tiene medianas más altas en anterioridad inmediata (6 vs. 3) y anterioridad lejana (6 vs. 5), pero más baja en momento no terminado (3 vs. 4). En general, el grupo español muestra cajas más compactas (menor dispersión) en las condiciones donde tiene medianas extremas, mientras que el grupo eslovaco mantiene rangos intercuartílicos más amplios en casi todas las condiciones." caption="Figura 4. Gráfico de cajas comparando juicios de aceptabilidad de los dos tiempos verbales (PPC vs. PPS) según el tipo de modificador adverbial (anterioridad inmediata, anterioridad lejana, momento no terminado) y la lengua materna (eslovaco vs. español). La línea dentro de cada caja indica la mediana, los puntos representan valores atípicos." %}

Si sustituyes la función `add_boxplot() |>` por `add_line() |>`, podemos visualizar los juicios medios mediante un [gráfico de líneas](https://perma.cc/93GW-DZ3G): 

```r
linechart01 <- resumen |>
  tidyplot(x = adverb_type, y = media, color = group) |>
  add_line() |>
  adjust_x_axis_title("Tipo de modificador adverbial") |>
  adjust_x_axis(rotate_labels = TRUE) |>
  adjust_y_axis_title("Juicio medio de aceptabilidad") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7) |>
  adjust_legend_title("Grupo") |>
  adjust_title("Interacción entre el tipo de modificador adverbial, el tiempo verbal y  el grupo en los juicios de aceptabilidad") |>
  adjust_colors(new_colors = c("#2C7BB6", "#D7191C")) |>
  split_plot(by = tense)
linechart01
```
{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-05.png" alt="La Figura 5 es un diagrama de líneas con dos paneles que comparan los juicios medios de aceptabilidad (escala 1-7) de dos grupos, los aprendientes y los nativos, frente a tres tipos de modificador adverbial (anterioridad inmediata, anterioridad lejana y momento no terminado). Cada panel corresponde a un tiempo verbal: PPC y PPS. En PPC, los nativos asignan juicios bajos a anterioridad lejana y juicios altos a momento no terminado, invirtiendo su relación con los aprendientes; en PPS, los nativos puntúan alto la anterioridad lejana pero caen por debajo de los aprendientes en momento no terminado." caption="Figura 5. Juicios medios de aceptabilidad por tipo de modificador adverbial y grupo, divididos por el tiempo verbal." %}

A diferencia del gráfico de violín en la Figura 4 que muestra los valores centrales y la dispersión, el gráfico de líneas muestra el [patrón de interacción](https://perma.cc/5FZA-M7GX) entre el tiempo verbal y el tipo de adverbio para los dos grupos (los hablantes nativos versus los aprendientes).  

### Más gráficos facetados para comparar grupos

Como ya has visto en el apartado anterior, las facetas permiten dividir un gráfico en varios paneles según los niveles de una variable categórica, lo que facilita la comparación visual entre grupos. Por ejemplo, si quieres comparar los juicios medios de los dos grupos por separado, puedes combinar un [gráfico de barras](https://perma.cc/HV2T-E3HR) con la función `split_plot(by = group)` para generar un panel independiente para cada grupo.

```r
barchart01 <- datos |>
  tidyplot(x = tense, y = rating, color = adverb_type) |>
  add_mean_bar(alpha = 0.7) |>
  add_sem_errorbar() |>
  add_mean_value() |>
  adjust_x_axis_title("Tiempo verbal") |>
  adjust_y_axis_title("Juicio de aceptabilidad (1–7)") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7) |>
  adjust_legend_title("Tipo de modificador") |>
  adjust_title("Las medias de los juicios por grupo, tiempo verbal y modificador adverbial") |>
  split_plot(by = group)
barchart01
```
{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-06.png" alt="La Figura 6 es un gráfico de barras con dos paneles que muestran las medias de juicios de aceptabilidad (1-7) y barras de error que indican el error estándar. El gráfico compara los juicios de los hablantes nativos y los aprendientes de español, según tiempo verbal (PPC, PPS) y tipo de modificador adverbial (anterioridad inmediata, anterioridad lejana, momento no terminado). Cada panel corresponde a un grupo: aprendientes y nativos. Los nativos muestran un patrón claro de complementariedad: anterioridad inmediata y anterioridad lejana se prefieren con el PPS, momento no terminado con el PPC. Los aprendientes muestran diferencias generalmente más moderadas entre condiciones." caption="Figura 6. Juicios medios de aceptabilidad (escala 1–7) para las combinaciones de tiempo verbal (PPC, PPS) y tipo de modificador adverbial en aprendientes de español y hablantes nativos. Las barras representan la media de cada condición y las líneas de error indican el error estándar." %}

El gráfico de barras también muestra que en el grupo de los aprendientes, las medias son similares entre los tres tipos de adverbios con cada tiempo verbal, mientras que los hablantes nativos prefieren el PPC con momento no terminado, seguido de anterioridad inmediata y anterioridad lejana, y el PPS con anterioridad lejana, seguida de anterioridad inmediata y momento no terminado. Un dato interesante es la puntuación (media ≈ 2.6) de la combinación del PPS con el momento no terminado por los hablantes nativos (no la rechazan completamente), la cual se puede explicar debido al tipo de modificadores adverbiales de momento no terminado utilizados en este estudio (*hoy*, *esta mañana*, *esta semana*, en vez de *todavía*, *aún*, etc.). Algunos de estos modificadores adverbiales (por ejemplo, *esta mañana*) se refieren a un período que puede considerarse concluido dentro de un marco temporal más amplio (*esta mañana* = un lapso que ya terminó el día de hoy).

Para visualizar las correlaciones entre la variable dependiente y las variables independientes, `tidyplots` te permite crear [gráficos de dispersión](https://perma.cc/4PCR-AJCJ). Por ejemplo, si te interesa explorar la relación entre la edad de adquisición del español `aoa` y los juicios medios de aceptabilidad para los dos grupos de aprendientes `bilingual` versus `ELE`, filtras los datos para seleccionar solo los aprendientes, los agrupas por participante, edad de adquisición y tipo de instrucción, calculas las medias por participante y visualizas la relación entre la edad de adquisición y los juicios de aceptabilidad, diferenciando entre aprendientes bilingües y aprendientes con ELE.

```r
scatterplot01 <- datos |>
  filter(group == "learner") |>
  group_by(participant_id, aoa, instruction) |>
  summarise(media_juicio = mean(rating), .groups = "drop") |>
  tidyplot(x = aoa, y = media_juicio, color = instruction) |>
  add_data_points() |>
  adjust_x_axis_title("Edad de adquisición del español") |>
  adjust_y_axis_title("Juicio medio de aceptabilidad") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7) |>
  adjust_legend_title("Tipo de instrucción") |>
  adjust_title("Juicios medios según el tipo de instrucción: Bilingüe versus ELE") |>
  adjust_colors(new_colors = c("#1B7837", "#762A83")) 
scatterplot01
```
{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-07.png" alt="La Figura 7 es un diagrama de dispersión que muestra la relación entre la edad de adquisición del español (7-18 años, eje X) y los juicios medios de aceptabilidad (1–7, eje Y) para los aprendientes con instrucción bilingüe y para los de instrucción ELE. No hay una diferencia clara y consistente entre los dos grupos en cuanto a nivel de aceptabilidad, y los juicios se distribuyen de manera relativamente similar en todo el rango de edades, sin una tendencia clara asociada a la edad de adquisición." caption="Figura 7. Gráfico de dispersión que representa la relación entre la edad de adquisición del español y los juicios medios de aceptabilidad en el grupo de aprendientes por tipo de instrucción (bilingüe versus ELE). Cada punto representa la media de juicios de un participante." %}

El gráfico de dispersión indica que ambos grupos tienen sus juicios concentrados cerca del punto medio de la escala y los puntos de los dos grupos están entremezclados entre sí, sin mostrar una correlación con la edad de adquisición. 

### `tidyplots` versus `ggplot2` 

`ggplot2` se basa en la idea de que todo gráfico puede describirse como la combinación de: un conjunto de datos, un mapeo de variables a propiedades visuales (`aesthetics`: posición, color, forma, tamaño) y uno o más objetos geométricos (`geoms`: puntos, líneas, barras, violines). Esta estructura modular hace que `ggplot2` sea más prolijo que `tidyplots` (es decir, requiere más código), pero también mucho más flexible.

La estructura básica de un gráfico con `ggplot2` es:

```r
ggplot(datos, aes(x = variable_x, y = variable_y, color = grupo)) +
  geom_[tipo]() +
  labs(x = "etiqueta x", y = "etiqueta y") +
  theme_classic()
```
Para aprender a visualizar los gráficos que has visto en esta lección hasta ahora (gráficos de dispersión, diagramas de barras y diagramas de caja) con `ggplot2`, te recomendamos la lección de Igor Sosa Mayor y Nabeel Siddiqui [Visualizando datos urbanos y demográficos en R con ggplot2](/es/lecciones/datos-urbanos-demograficos-r-ggplot2). Si te gustaría aprender cómo organizar tus datos en el formato `tidy` y cómo utilizar el paquete `dplyr` para manipular tus datos, te recomendamos la lección [Administración de datos en R](/es/lecciones/administracion-de-datos-en-r) de Nabeel Siddiqui. 

En la siguiente sección verás algunos gráficos para ejemplificar cómo puedes complementar `tidyplots` con `ggplot2` o recurrir a `ggplot2` para combinar múltiples tipos de geometrías o facetas en dos dimensiones (filas y columnas). 
 
### Complementar `tidyplots` con `ggplot2` mediante la función `add()`
`tidyplots` se puede complementar con `ggplot2` mediante la función `add()` dentro de una cadena de *pipes* de `tidyplots` con `|>`  para añadir funciones `geom`, por ejemplo, `geom_hline()`, `geom_point()` o `geom_text()`. En nuestro caso, podrías modificar en `ggplot2` el gráfico de dispersión en la Figura 6 añadiendo una línea de regresión sin intervalo de confianza y/o una línea horizontal punteada en el valor de la media global de todas las medias de aceptabilidad:

```r
scatterplot02 <- scatterplot01 |>
  add(ggplot2::geom_smooth(method = "lm", se = FALSE)) |>
  add(ggplot2::geom_hline(yintercept = mean(resumen$media),
                           linetype = "dotted", color = "black")) |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7)
scatterplot02
```
El resultado de esta modificación muestra dos líneas de regresión para cada grupo y una línea de la media global de los juicios de todos los aprendientes, lo que permite no solo ver si los participantes con `aoa` más alta están por debajo de esa media, sino también comparar la tendencia de cada grupo (`bilingual` versus `ELE`) con respecto al rendimiento medio general:

{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-08.png" alt="La Figura 8 es un diagrama de dispersión que muestra la relación entre la edad de adquisición del español (7-18 años, eje X) y los juicios medios de aceptabilidad (1-7, eje Y) para los aprendientes con instrucción bilingüe y ELE, con una línea de tendencia añadida para cada grupo. La línea del grupo bilingüe muestra una leve tendencia positiva, mientras que la del grupo ELE se mantiene prácticamente plana. Aun así, ambas líneas convergen alrededor de un valor similar (~4.2-4.5) en las edades más altas, por lo que la diferencia entre grupos sigue sin ser marcada." caption="Figura 8. Gráfico de dispersión que representa la relación entre la edad de adquisición del español y los juicios medios de aceptabilidad en el grupo de aprendientes por tipo de instrucción (bilingüe versus ELE), con líneas de tendencia. Cada punto representa la media de juicios de un participante." %}

La línea verde (instrucción bilingüe) indica que entre los participantes con instrucción bilingüe, la edad más alta se relaciona con juicios más altos (media ≈ 4.5) y la edad más temprana con juicios más bajos (media ≈ 3.8), mientras que para los participantes con instrucción ELE (línea morada), no se asocia con cambios en los juicios medios (media ≈ 4.2 - 4.3 en todo el rango de edades). 

Para resaltar visualmente las diferencias entre los dos grupos de participantes, puedes diferenciar los dos grupos mediante puntos de dos colores distintos y dos formas distintas mediante la función add `ggplot2::geom_point`. Primero, calculas las medias por participante y después creas un gráfico de dispersión con círculos naranjas (grupo `bilingual`) y triángulos azules (grupo `ELE`).

```r
library(dplyr)
datos_means <- datos |>
  filter(group == "learner") |> 
  group_by(participant_id, aoa, instruction) |>
  summarise(mean_rating = mean(rating, na.rm = TRUE), .groups = "drop")

scatterplot03 <- datos_means |>
  tidyplot(x = aoa, y = mean_rating, color = instruction) |>
  add(ggplot2::geom_point(aes(shape = instruction), size = 2)) |>
  adjust_colors(new_colors = c("bilingual" = "#E69F00", "ELE" = "#0072B2")) |>
  adjust_title("Juicios medios según el tipo de instrucción: Bilingüe versus ELE") |>
  adjust_y_axis(limits = c(1, 7), breaks = 1:7)

scatterplot03
```
El resultado de este código es el siguiente gráfico: 

{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-09.png" alt="La Figura 9 es un diagrama de dispersión que muestra la relación entre la edad de adquisición del español (eje X, 7-18 años) y el juicio medio de aceptabilidad (eje Y, escala 1-7), diferenciando el tipo de instrucción mediante forma y color: círculos naranjas para bilingüe y triángulos azules para ELE. Al igual que en el diagrama de dispersión anterior, no hay una diferencia clara y consistente entre los dos grupos, y los juicios se distribuyen de manera relativamente similar en todo el rango de edades." caption="Figura 9. Gráfico de dispersión que muestra la relación entre la edad de adquisición del español y los juicios medios de aceptabilidad por tipo de instrucción (bilingüe versus ELE). Cada punto representa la media de juicios de un participante." %}

### Faceting con `facet_grid` para comparar dos factores

En esta lección has visto que `tidyplots` te permite incorporar facetas para dividir el gráfico en paneles mediante la [función `split_plot()`](https://perma.cc/8BSM-TE8T), lo que facilita la comparación visual entre grupos. Sin embargo, si quieres crear un gráfico de violín parecido a la Figura 3, pero prefieres dividirlo en una cuadrícula de paneles según dos variables simultáneamente (una en filas y otra en columnas), necesitarás recurrir a la [función `facet_grid()` de `ggplot2`](https://perma.cc/ZV5M-K8RP). Esto es muy útil cuando se quiere visualizar la interacción entre el tiempo verbal (filas) y el tipo de instrucción (columnas) para los aprendientes en un solo gráfico:

```r
matrix <- datos |>
  filter(group == "learner") |>
  ggplot(aes(x = adverb_type, y = rating, fill = tense)) +
  geom_violin(alpha = 0.3, trim = TRUE, bounds = c(1, 7)) +
  geom_boxplot(width = 0.15, alpha = 0.8, outlier.size = 0.8) +
  facet_grid(tense ~ instruction,
             labeller = labeller(
               tense       = c(PPS = "Pret. Perf. simple", PPC = "Pret. Perf. compuesto"),
               instruction = c(bilingual = "Bilingüe", ELE = "ELE"))) +
  scale_fill_manual(values = c(PPS = "#4DAC26", PPC = "#D01C8B"),
                    guide = "none") +
  scale_y_continuous(limits = c(1, 7), breaks = 1:7) +
  labs(title = "Matriz de gráficos de violín",
  x = "Tipo de modificador adverbial",
  y = "Juicio de aceptabilidad") +
  theme_bw(base_size = 11) +
  theme(axis.text.x = element_text(angle = 55, hjust = 1),
        strip.background = element_rect(fill = "grey90"),
        plot.title = element_text(hjust = 0.5))
 matrix
 ```       

{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-10.png" alt="La Figura 10 es una matriz de gráficos de violín con diagramas de caja que muestra los juicios de aceptabilidad (1–7) según el tipo de instrucción (Bilingüe versus ELE), el tiempo verbal (PPC versus PPS) y el tipo de modificador adverbial. El PPC con anterioridad inmediata muestra puntuaciones más altas en ambos grupos que anterioridad lejana y momento no terminado, mientras que el PPS obtiene las puntuaciones más altas con anterioridad lejana, seguida por el momento no terminado y anterioridad inmediata." caption="Figura 10. Matriz de diagramas de violín que muestra la distribución de los juicios de aceptabilidad por tipo de instrucción (Bilingüe versus ELE), tiempo verbal (pretérito perfecto compuesto versus pretérito perfecto simple) y tipo de modificador adverbial. Cada violín muestra la densidad de las respuestas y el diagrama de caja integrado indica la mediana y el rango intercuartílico. Los puntos representan valores atípicos." %}

La matriz de gráficos de violín con diagramas de caja indica una interacción entre tiempo verbal y tipo de adverbio en el grupo de aprendientes: la anterioridad lejana y el momento no terminado obtienen las puntuaciones más bajas con el PPC (ambos grupos: mediana ≈ 4), pero más altas con el PPS (grupo bilingüe: mediana ≈ 4, grupo ELE: mediana ≈ 5). La anterioridad inmediata se mantiene en valores altos en combinación con el PPC (ambos grupos: mediana ≈ 6-7) y más bajos con el PPS (ambos grupos: mediana ≈ 3). Es destacable que los dos grupos de aprendientes muestren patrones bastante parecidos en las dos filas, aunque el grupo ELE presenta una distribución más dispersa con el PPC y puntuaciones ligeramente más altas en la fila de PPS. 


### Matriz de gráficos de dispersión 

Para explorar simultáneamente las relaciones entre todas las variables continuas de los aprendientes, la [matriz de diagramas de dispersión](https://perma.cc/4PCR-AJCJ) es una herramienta muy eficiente. Se genera con la función `pairs()` del paquete `base R`. 

```r
slovak <- datos[datos$l1 == "Slovak", ]

slovak_means <- slovak %>%
   group_by(participant_id, instruction, aoa, years_learning) %>%
   summarise(mean_rating = mean(rating, na.rm = TRUE), .groups = "drop")
   
pairs(slovak_means[, c("mean_rating", "aoa", "years_learning")],
      col  = c("red", "green")[slovak_means$instruction],
      pch  = c(1, 4)[slovak_means$instruction],
      main = "Matriz de Gráficos de dispersión",
      oma  = c(4, 4, 6, 6))   

legend("right",
       legend = levels(slovak_means$instruction),
       col    = c("red", "green"),
       pch    = c(1, 4),
       title  = "Instruction",
       cex    = 0.4,  xpd    = NA)     
```
{% include figure.html filename="es-or-visualizacion-juicios-aceptabilidad-tidyplots-ggplot2-11.png" alt="La Figura 11 es una matriz de diagramas de dispersión de 3x3 paneles que muestra las relaciones entre tres variables (juicio medio de aceptabilidad, edad de adquisición del español y años de aprendizaje) para los aprendientes, diferenciando el tipo de instrucción mediante símbolo y color (círculos rojos para bilingüe y cruces verdes para ELE). La relación entre el juicio medio de aceptabilidad y las otras dos variables no muestra una tendencia clara, con puntos dispersos en todo el rango sin importar el tipo de instrucción. La relación entre la edad de adquisición y años de aprendizaje muestra una tendencia negativa." caption="Figura 11. Matriz de gráficos de dispersión entre tres variables: juicio medio de aceptabilidad de los aprendientes, edad de adquisición del español y años de aprendizaje, diferenciando el tipo de instrucción (bilingüe: círculos rojos; ELE: cruces verdes)." %}

Esta matriz de diagramas de dispersión muestra las asociaciones entre el juicio medio de aceptabilidad (`mean_rating`), la edad de adquisición (`aoa`) y los años de aprendizaje (`years_learning`) según el grupo (círculos rojos para el grupo bilingüe y cruces verdes para el grupo ELE). En general, no se observan correlaciones lineales fuertes entre las variables, aunque destaca una posible correlación negativa entre `aoa` y `years_learning`. Los dos grupos presentan una distribución solapada en la mayoría de los paneles, con diferencias leves en `mean_rating`. 

## Análisis estadístico: modelo de enlace acumulativo mixto 

### ¿Qué son los modelos mixtos y para qué sirven?

[Un modelo mixto](https://perma.cc/QD49-V3VQ), también llamado modelo de efectos mixtos o modelo multinivel, es un modelo estadístico que incluye dos tipos de efectos:

- Efectos fijos: los predictores cuyo efecto quieres estimar y generalizar; en nuestro caso, el tiempo verbal, el tipo de modificador adverbial, el grupo (nativo o aprendiente) y las diferencias individuales. Se llaman ‘fijos’ porque asumes que representan efectos constantes en la población de interés.
- Efectos aleatorios: fuentes de variabilidad que no te interesa estimar directamente, pero que debes tener en cuenta para no distorsionar las estimaciones de los efectos fijos. En un diseño con medidas repetidas, los participantes y los ítems son efectos aleatorios típicos: cada participante tiene su propio ‘nivel de base’ de aceptabilidad, y cada ítem tiene su propio nivel de dificultad, independientemente de la condición experimental.

### ¿Cuándo conviene usar un modelo mixto? 

Los modelos mixtos son apropiados cuando se cumplen una o más de las siguientes condiciones:

- Los datos tienen estructura de medidas repetidas: cada participante contribuye con más de una observación (como en cualquier experimento con múltiples ítems).
- Los datos tienen estructura jerárquica o anidada: los participantes están agrupados dentro de aulas, centros educativos, regiones, etc.
- Trabajas con muestras de participantes e ítems que son representativas de poblaciones más amplias y quieres generalizar las conclusiones más allá de los participantes e ítems concretos del estudio.
- La variabilidad entre unidades (participantes, ítems, grupos) es grande y podría enmascarar o inflar los efectos de interés.

El artículo [Using Mixed Effects Models to Analyze Acceptability Ratings](https://perma.cc/62MF-7NPZ) (en inglés) ofrece un tutorial detallado en inglés sobre cómo utilizar los modelos de efectos mixtos para analizar juicios de aceptabilidad, mientras que en el artículo [Rating norms should be calculated from cumulative link mixed effects models](https://perma.cc/4J46-C26J) (en inglés) puedes encontrar una explicación detallada de por qué los datos de escalas Likert deberían analizarse utilizando modelos mixtos lineales acumulativos (CLMM).

### Efectos aleatorios: interceptos y pendientes

El tipo más sencillo de efecto aleatorio es el intercepto aleatorio: permite que cada participante (o ítem) tenga su propio punto de partida en la escala de respuesta. En notación de R con los paquetes `lme4` u `ordinal`, se especifica como `(1 | participant_id)`.

Un paso más es incluir también pendientes aleatorias: permiten que el efecto de una variable experimental, por ejemplo, el efecto del tiempo verbal, varíe entre participantes. Si algunos aprendientes son muy sensibles a la distinción PPS/PPC y otros no, una pendiente aleatoria para `tense` `(1 + tense | participant_id)` capturará esa heterogeneidad. Las pendientes aleatorias hacen el modelo más realista, pero también más exigente en términos de datos; con muestras pequeñas pueden generar problemas de convergencia. 
Una explicación visual de la diferencia entre los interceptos y las pendientes aleatorias se puede consultar en [este enlace](http://mfviz.com/hierarchical-models/).

### Instalación y carga del paquete `ordinal`

Primero, instala y carga los paquetes `ordinal` y `emmeans`.  

```r
install.packages(c("ordinal", "emmeans"))
library(ordinal)
library(emmeans)
```

### Modelo 1: efecto del grupo y las variables lingüísticas

Después, prepara las variables para todos nuestros modelos estadísticos: transforma la variable dependiente en factor ordenado para su uso en el CLMM y convierte las variables `group`, `instruction`, `tense` y `adverb_type` en factores. Después estandariza las variables continuas (`aoa` y `years_learning`) mediante puntuaciones z (M = 0, DT = 1). También filtra el *dataframe* `datos` para incluir solo a los aprendientes (para luego utilizarlo en los modelos 2.1 y 2.2).

```r
datos <- datos |>
  mutate(across(c(group, instruction, tense, adverb_type), as.factor))
datos$rating_ord <- factor(datos$rating, ordered = TRUE)
datos_aprendientes <- datos |>
  filter(group == "learner")
datos_aprendientes$aoa_s <- as.numeric(scale(datos_aprendientes$aoa))
datos_aprendientes$years_learning_s <- as.numeric(scale(datos_aprendientes$years_learning))
```
#### Ajuste y selección del modelo 1

El primer modelo compara hablantes nativos y aprendientes, incluyendo como efectos fijos el grupo, y también el tiempo verbal y el tipo de modificador adverbial así como su interacción. 
Con respecto a la especificación de los efectos aleatorios, te sugerimos seguir las recomendaciones de [Barr et al. (2013)](https://doi.org/10.1016/j.jml.2012.11.001) (en inglés) sobre estructuras de efectos aleatorios máximas (especificar la estructura máxima justificada teóricamente para el diseño experimental). En un experimento con tu diseño (cada participante evaluó ítems en ambos tiempos verbales en combinación con los tres tipos de modificadores adverbiales), esto significa que incluirás un intercepto aleatorio y pendientes aleatorias para el tiempo verbal, el tipo de adverbio y su interacción, agrupados por el participante  `(1 + tense * adverb_type | participant_id)`. Para controlar la variabilidad asociada a los ítems lingüísticos, añadirás un intercepto aleatorio por ítem  `(1 | item_id)`. La variable `group` no se incluyó como pendiente aleatoria porque cada participante pertenece a un único grupo, por lo cual su efecto no varía dentro de cada participante:  

```r
modelo1.1 <- clmm(
  rating_ord ~ group * tense * adverb_type +
   (1 + tense * adverb_type | participant_id) + (1 | item_id),
  data = datos,
  link = "logit",
  threshold = "flexible"
)
summary(modelo1.1)
```
También puedes ajustar un segundo modelo con la estructura de efectos aleatorios simplificada, eliminando la pendiente aleatoria para el tipo de modificador adverbial y su interacción con el tiempo verbal, manteniendo únicamente la pendiente aleatoria para el tiempo verbal `(1 + tense | participant_id)`: 

```r
modelo1.2 <- clmm(
  rating_ord ~ group * tense * adverb_type +
    (1 + tense | participant_id) +
    (1 | item_id),  
  data = datos,
  link = "logit",
  threshold = "flexible"
)
summary(modelo1.2)
```
Puedes comparar los modelos 1.1 y 1.2 mediante las siguientes pruebas: 

```r
AIC(modelo1.1, modelo1.2) 
BIC(modelo1.1, modelo1.2) 
anova(modelo1.1, modelo1.2)
summary(modelo1.1)
summary(modelo1.2)
```
Al comparar dos modelos, se prefiere aquel con los valores más bajos de AIC y BIC. Sin embargo, si [el p-valor de la prueba de razón de verosimilitudes (Likelihood ratio test, LRT)](https://perma.cc/R3AT-Q5QR) obtenido mediante la función `anova` es significativo (p < .05), se elige el modelo más complejo, ya que se ajusta notablemente mejor a los datos. En este ejemplo, los valores de AIC y BIC son más bajos para el modelo 1.2 y la prueba de razón de verosimilitud no resultó estadísticamente relevante, lo que significa que el modelo 1.2 ofrece un mejor equilibrio entre ajuste y complejidad que el modelo 1.1 [^3]
Puedes reportar e interpretar el resultado del modelo 1.2 de la siguiente manera [^4]: 

| Term | β | SE | z | p |
|---|---:|---:|---:|---:|
| group (native) | -2.51333 | 0.33600 | -7.480 | 7.42e-14 |
| tense (PPS) | -2.66148 | 0.21019 | -12.662 | < 2e-16 |
| adverb_type (anterioridad_lejana) | -2.35648 | 0.19970 | -11.800 | < 2e-16 |
| adverb_type (momento_no_terminado) | -1.45610 | 0.19534 | -7.454 | 9.05e-14 |
| group:tense | 5.65698 | 0.42559 | 13.292 | < 2e-16 |
| group:adverb_type (anterioridad_lejana) | -0.11794 | 0.39330 | -0.300 | 0.764 |
| group:adverb_type (momento_no_terminado) | 5.07471 | 0.41145 | 12.334 | < 2e-16 |
| tense:adverb_type (anterioridad_lejana) | 3.71661 | 0.28346 | 13.111 | < 2e-16 |
| tense:adverb_type (momento_no_terminado) | 2.23242 | 0.27384 | 8.152 | 3.57e-16 |
| group:tense:adverb_type (anterioridad_lejana) | 0.02454 | 0.56621 | 0.043 | 0.965 |
| group:tense:adverb_type (momento_no_terminado) | -9.96643 | 0.59353 | -16.792 | < 2e-16 |


El modelo 1.2 indica que, en la condición de referencia (PPC con anterioridad inmediata), los hablantes nativos muestran juicios significativamente más bajos que los aprendientes (β = −2.51, z = −7.48, p < 0.001). Asimismo, para los aprendientes, el PPS recibe juicios significativamente más bajos que el PPC en esta condición (β = −2.66, z = −12.66, p < 0.001), y tanto la anterioridad lejana (β = −2.36, z = −11.80, p < 0.001) como el momento no terminado (β = −1.46, z = −7.45, p < 0.001) reciben juicios significativamente más bajos entre los aprendientes que la anterioridad inmediata cuando se combinan con el PPC.
Con respecto a las interacciones de dos vías, el contraste entre PPC y PPS en la anterioridad inmediata mostró diferencias estadísticamente significativas entre nativos y aprendientes (β = 5.66, z = 13.29, p < 0.001). Mientras que los aprendientes valoran el PPC más alto que el PPS en la condición de anterioridad inmediata, este patrón se invierte en los nativos, quienes valoran el PPS más alto que el PPC. De forma similar, la diferencia entre el momento no terminado y la anterioridad inmediata (dentro del PPC) varió significativamente entre grupos (β = 5.07, z = 12.33, p < 0.001). En cambio, la diferencia correspondiente para la anterioridad lejana no varió significativamente entre grupos (β = −0.12, z = −0.30, p = 0.76). Por otro lado, las interacciones entre tiempo verbal y tipo de modificador adverbial revelan que, para los aprendientes, tanto la anterioridad lejana (β = 3.72, z = 13.11, p < 0.001) como el momento no terminado (β = 2.23, z = 8.15, p < 0.001) reciben juicios relativamente más altos con el PPS que con el PPC, respecto a la anterioridad inmediata.
Por último, el modelo reveló una interacción triple significativa entre grupo, tiempo verbal y tipo de modificador adverbial para el momento no terminado (β = −9.97, z = −16.79, p < 0.001), lo que indica que el patrón de interacción entre tiempo verbal y modificador adverbial difiere significativamente entre nativos y aprendientes específicamente para este modificador. En cambio, la interacción triple correspondiente para la anterioridad lejana no fue significativa (β = 0.02, z = 0.04, p = 0.97).

Después de ajustar los modelos e interpretar sus coeficientes, puedes obtener medias marginales estimadas y comparaciones por pares con [corrección de Bonferroni](https://perma.cc/CC7K-EXQ7), utilizando el paquete `emmeans`. Para el modelo 1.2: 

```r
emm1 <- emmeans(modelo1.2, ~ group | tense * adverb_type)
emm1
pairs(emm1, adjust = "bonferroni", cross.adjust = "bonferroni")
```
Los resultados muestran las diferencias entre los dos grupos de participantes en todas las combinaciones del PPC y PPS con los modificadores adverbiales [^5]: 

| Tense | Adverb type | Contrast | Estimate | SE | z | p |
|---|---|---|---:|---:|---:|:---|
| PPC | anterioridad_inmediata | learner - native | 2.51 | 0.336 | 7.480 | < .0001 |
| PPS | anterioridad_inmediata | learner - native | -3.14 | 0.322 | -9.769 | < .0001 |
| PPC | anterioridad_lejana | learner - native | 2.63 | 0.356 | 7.400 | < .0001 |
| PPS | anterioridad_lejana | learner - native | -3.05 | 0.350 | -8.711 | < .0001 |
| PPC | momento_no_terminado | learner - native | -2.56 | 0.355 | -7.206 | < .0001 |
| PPS | momento_no_terminado | learner - native | 1.75 | 0.305 | 5.722 | < .0001 |


### Modelo 2: diferencias individuales en el grupo de los aprendientes

El segundo modelo se ajusta únicamente con los datos de los aprendientes, por lo cual era necesario primero filtrar el dataframe `datos`  para incluir solo a los aprendientes e incluir como predictores adicionales las diferencias individuales. 

```r
modelo2.1 <- clmm(
  rating_ord ~ tense * adverb_type +
               instruction + aoa_s + years_learning_s +
              (1 + tense * adverb_type | participant_id) + (1 | item_id),
  data      = datos_aprendientes,
  link      = "logit",
  threshold = "flexible"
)
summary(modelo2.1)
```
Igual que con el modelo 1, aquí también puedes ajustar un segundo modelo con la estructura de los efectos aleatorios simplificada y comparar los dos modelos:  

```r
modelo2.2 <- clmm(
  rating_ord ~ tense * adverb_type +
               instruction + aoa_s + years_learning_s +
               (1 + tense | participant_id) + (1 | item_id),     
  data      = datos_aprendientes,
  link      = "logit",
  threshold = "flexible"
)
summary(modelo2.2)
```
Igual que en el caso anterior, la comparación de los dos modelos favorece al modelo 2.2 para explicar los datos. 

El resultado del modelo 2.2 está resumido en la siguiente tabla:

| Term | β | SE | z | p |
|---|---:|---:|---:|---:|
| tense (PPS) | -2.64508 | 0.21284 | -12.427 | < 2e-16 |
| adverb_type (anterioridad_lejana) | -2.34493 | 0.20142 | -11.642 | < 2e-16 |
| adverb_type (momento_no_terminado) | -1.45910 | 0.19646 | -7.427 | 1.11e-13 |
| instruction (ELE) | 0.17933 | 0.18327 | 0.978 | 0.328 |
| aoa_s | 0.12557 | 0.08840 | 1.420 | 0.155 |
| years_learning_s | -0.03803 | 0.08778 | -0.433 | 0.665 |
| tense:adverb_type (anterioridad_lejana) | 3.68159 | 0.28551 | 12.895 | < 2e-16 |
| tense:adverb_type (momento_no_terminado) | 2.22037 | 0.27412 | 8.100 | 5.49e-16 |

El modelo 2.2 reveló que, en la condición de referencia (PPC con anterioridad inmediata), los aprendientes valoran al PPS significativamente por debajo del PPC (β = −2.64, z = −12.43, p < 0.001). Asimismo, tanto la anterioridad lejana (β = −2.34, z = −11.64, p < 0.001) como el momento no terminado (β = −1.46, z = −7.43, p < 0.001) reciben valoraciones significativamente más bajas que la anterioridad inmediata en combinación con el PPC.
Las interacciones mostraron que la diferencia entre el PPS y el PPC varió según el tipo de modificador: tanto en la anterioridad lejana (β = 3.68, z = 12.89, p < 0.001) como en el momento no terminado (β = 2.22, z = 8.10, p < 0.001), el PPS recibió una valoración relativamente más favorable frente al PPC que en la anterioridad inmediata. En la anterioridad lejana, la dirección de la diferencia se invierte, mientras que en el momento no terminado el PPS sigue siendo menos aceptable que el PPC, aunque la diferencia se reduce (≈ −0.43). 
Curiosamente, ninguna de las variables individuales resultó estadísticamente significativa. 

### Ampliación: codificación de contrastes
Como se puede observar en los resúmenes de los modelos 1.2 y 2.2, los coeficientes expresan diferencias directas con respecto a una categoría de referencia concreta. En R, de forma predeterminada, esta categoría es el primer nivel del factor, que es el primero en orden alfabético (`learner`, `PPC`, `anterioridad_inmediata` en el modelo 1.2, y `PPC`, `anterioridad_inmediata`, `bilingual` en el modelo 2.2). Si quieres fijar otra categoría de referencia, puedes hacerlo con `relevel()` antes de ajustar el modelo. Por ejemplo, si quieres interpretar los coeficientes con respecto a los hablantes nativos, PPS y anterioridad lejana, fija las categorías de referencia de la siguiente manera: 

```r
datos$group <- relevel(datos$group, ref = "native")
datos$tense <- relevel(datos$tense, ref = "PPS")
datos$adverb_type <- relevel(datos$adverb_type, ref = "anterioridad_lejana")
```

La interpretación de los coeficientes respecto de una categoría de referencia es consecuencia de la codificación de tratamiento (*treatment coding* o *codificación dummy*) para los predictores categóricos (`group`, `tense`, `adverb_type`, `instruction`), que es la que R aplica de forma predeterminada a los predictores categóricos. En un modelo con interacciones, esta codificación hace que el coeficiente de cada predictor represente su efecto simple, es decir, su efecto en el nivel de referencia de los demás predictores, y no su efecto principal. En concreto, el coeficiente del grupo (nativos) cuantifica la diferencia en la escala de log-odds entre nativos y aprendientes únicamente en la condición de referencia (PPC con anterioridad inmediata), y los términos de interacción reflejan cómo varía esta diferencia en las demás condiciones de tiempo verbal y de tipo de modificador adverbial. 

Sin embargo, si quieres describir los efectos principales —es decir, el efecto de cada predictor promediado entre los niveles de los demás— sin depender de una categoría de referencia concreta, conviene que utilices una codificación por desviación (*deviation coding*) antes de ajustar el modelo: 

```r
contrasts(datos$group) <- c(-0.5, 0.5)
contrasts(datos$tense) <- c(-0.5, 0.5)
contrasts(datos$instruction) <- c(-0.5, 0.5)
contrasts(datos$adverb_type) <- contr.sum(3)/2 
```

Con esta codificación, el intercepto es la gran media en la escala de log-odds, y los coeficientes se interpretan en relación con ella: en los predictores de dos niveles (±0,5), el coeficiente expresa la diferencia entre ambos niveles (es decir, el doble de la desviación de cada nivel); en `adverb_type` (`contr.sum(3)/2`), cada coeficiente expresa el doble de la desviación de ese nivel respecto de la gran media.

Alternativamente, si quieres que los coeficientes sean directamente la desviación de cada nivel respecto de la gran media, usa `contr.sum()` sin reescalar (+1 y −1 en los predictores de dos niveles): 

```r
contrasts(datos$group)       <- contr.sum(2)
contrasts(datos$tense)       <- contr.sum(2)
contrasts(datos$adverb_type) <- contr.sum(3)
contrasts(datos$instruction) <- contr.sum(2)
```
Elige una de las dos opciones, no ambas. Después de aplicar la codificación deseada, verifica que los contrastes se aplicaron correctamente: 

```r
contrasts(datos$group)
contrasts(datos$tense)
contrasts(datos$adverb_type)
contrasts(datos$instruction)

```
Finalmente, ajusta el modelo como has visto en la sección *Ajuste y selección del modelo 1*.
Los coeficientes de los modelos y su interpretación dependen de la codificación de los predictores. Para aprender más sobre los tipos de codificación de las variables categóricas  mencionados en esta sección, te recomendamos leer el recurso [Coding schemes for categorical variables](https://perma.cc/5ZAS-XZ7U). Y, si quieres aprender cómo interpretar los coeficientes de los modelos con diferentes tipos de codificación, puedes consultar el artículo [Contrast coding choices in a decade of mixed models](https://perma.cc/2DC9-TWQY) (en inglés). 

## ¿Qué revelan los gráficos que las tablas no muestran?

La tabla de coeficientes del modelo en el apartado anterior puede reportar, por ejemplo, que la diferencia entre los juicios del PPC con los adverbios de anterioridad inmediata entre los aprendientes y los hablantes nativos es de 2.51. Pero esa diferencia puede esconder distribuciones muy distintas, por ejemplo, en los puntos exactos de la escala en los que los aprendientes bilingües y los de ELE dispersan sus juicios. Los  gráficos de violín que has aprendido a hacer en esta lección (Figuras 2, 3 y 10) hacen estas diferencias inmediatamente visibles.

Del mismo modo, los diagramas de dispersión con líneas de tendencia (Figura 8) revelan si la relación entre los años de aprendizaje y los juicios es lineal o no, si hay valores atípicos que puedan estar influyendo en el modelo, y si la relación difiere cualitativamente entre los dos grupos de instrucción. Nada de eso aparece en una tabla de coeficientes.

---

## Referencias

- Alkain Arizmendi, Maddi, María del Pilar García Mayo, and Leona Polyanskaya. "L3 Regressive Transfer: A Study of Null Objects in the Basque and Spanish Grammars of Advanced L3 English Speakers." *International Journal of Applied Linguistics* 36, no. 3 (2026): 2565–2578. [https://doi.org/10.1111/ijal.70090](https://doi.org/10.1111/ijal.70090).
- Arechabaleta Regulez, Begoña, and Silvina Montrul. "Production, Acceptability, and Online Comprehension of Spanish Differential Object Marking by Heritage Speakers and L2 Learners." *Frontiers in Psychology* 14 (2023): 1106613. [https://doi.org/10.3389/fpsyg.2023.1106613](https://doi.org/10.3389/fpsyg.2023.1106613).
- Badiola, Lucia, Rodrigo Delgado, Ariane Sande, and Sara Stefanich. "Code-switching Attitudes and their Effects on Acceptability Judgment Tasks." *Linguistic Approaches to Bilingualism* 8, no. 1 (2018): 5-24. [https://doi.org/10.1075/lab.16006.bad](https://doi.org/10.1075/lab.16006.bad).
- Barr, Dale J., Roger Levy, Christoph Scheepers, and Harry J. Tily. "Random Effects Structure for Confirmatory Hypothesis Testing: Keep it Maximal." *Journal of Memory and Language* 68, no. 3 (2013): 255-278. [https://doi.org/10.1016/j.jml.2012.11.001](https://doi.org/10.1016/j.jml.2012.11.001).
- Brehm, Laurel, and Phillip M. Alday. "Contrast Coding Choices in a Decade of Mixed Models." *Journal of Memory and Language* 125 (2022): 104334. [https://doi.org/10.1016/j.jml.2022.104334](https://doi.org/10.1016/j.jml.2022.104334).
- Bross, Fabian. Acceptability Ratings in Linguistics: A Practical Guide to Grammaticality Judgments, Data Collection, and Statistical Analysis. Version 1.0. Mimeo, 2019. [www.fabianbross.de/acceptabilityratings.pdf](https://perma.cc/8YH4-CSEP)
- Dominiccini, Eduardo. "Las Intuiciones y la Aceptabilidad en la Interfaz Semántica-Pragmática." *Saga. Revista de Letras* 7 (2017): 148-184. [https://doi.org/10.35305/sa.vi7.208](https://doi.org/10.35305/sa.vi7.208).
- Engler, Jan Broder. "Tidyplots Empowers Life Scientists with Easy Code‐based Data Visualization." *Imeta* 4, no. 2 (2025): e70018. [https://doi.org/10.1002/imt2.70018](https://doi.org/10.1002/imt2.70018).
- Formoso, Jesica. "Modelos Mixtos de Enlace Acumulativo (CLMM): Un Tutorial Paso a Paso en R". Zenodo, (2026, April 7). [https://doi.org/10.5281/zenodo.19445681](https://doi.org/10.5281/zenodo.19445681).
- García Mayo, María del Pilar. "Age, Length of Exposure and Grammaticality Judgements in the Acquisition of English as a Foreign Language." In *Age and the Acquisition of English as a Foreign Language*, edited by María del Pilar García Mayo and María Luisa García Lecumberri, 94–115. Clevedon: Multilingual Matters, 2003.
- Gondra, Ager. "Null Direct Object Clitics in Basque Spanish: A Study Across Four Generations." *Studies in Hispanic and Lusophone Linguistics* 14, no. 2 (2021): 349-384. [https://doi.org/10.1515/shll-2021-2048](https://doi.org/10.1515/shll-2021-2048).
- González Alonso, Jorge, Julian Villegas, and María del Pilar García Mayo. "English Compound and Non-compound Processing in Bilingual and Multilingual Speakers: Effects of Dominance and Sequential Multilingualism." *Second Language Research* 32, no. 4 (2016): 503-535. [https://doi.org/10.1177/0267658316642819](https://doi.org/10.1177/0267658316642819).
- Heisig, Jan Paul, and Merlin Schaeffer. "Why You Should Always Include a Random Slope for the Lower-level Variable Involved in a Cross-level Interaction." *European Sociological Review* 35, no. 2 (2019): 258-279. [https://doi.org/10.1093/esr/jcy053](https://doi.org/10.1093/esr/jcy053).
- Langsford, Steven, Amy Perfors, Andrew T. Hendrickson, Lauren A. Kennedy, and Danielle J. Navarro. "Quantifying Sentence Acceptability Measures: Reliability, Bias, and Variability." *Glossa: A Journal of General Linguistics* 3, no. 1 (2018): 37. [https://doi.org/10.5334/gjgl.396](https://doi.org/10.5334/gjgl.396).
- Leimkuhler, Isabelle. "Directness in Peninsular Spanish Requests: Native Speaker and Language Learner Perceptions." Master's thesis, University of Georgia, 2025. [https://openscholar.uga.edu/record/27336?v=pdf](https://perma.cc/4TG8-B39E).
- Matuschek, Hannes, Reinhold Kliegl, Shravan Vasishth, Harald Baayen, and Douglas Bates. "Balancing Type I Error and Power in Linear Mixed Models." *Journal of Memory and Language* 94 (2017): 305-315. [https://doi.org/10.1016/j.jml.2017.01.001](https://doi.org/10.1016/j.jml.2017.01.001). 
- Sprouse, Jon. "Acceptability Judgments and Grammaticality, Prospects and Challenges." *Syntactic Structures After 60* (2018): 195-224. 
- Schütze, Carson T., and Jon Sprouse. "Judgment Data." In *Research Methods in Linguistics*, edited by Robert J. Podesva and Devyani Sharma, 27-50. Cambridge: Cambridge University Press, 2013.
- Taylor, Jack E., Guillaume A. Rousselet, Christoph Scheepers, and Sara C. Sereno. "Rating Norms Should be Calculated from Cumulative Link Mixed Effects Models." *Behavior Research Methods* 55, no. 5 (2023): 2175-2196. [https://doi.org/10.3758/s13428-022-01814-7](https://doi.org/10.3758/s13428-022-01814-7).
- Toquero Unanue, Jasna, and María del Pilar García Mayo. "El Morfema–s en AICLE e ILE: La Estructura de la DP y las Tareas con/sin Límite de Tiempo." *Porta Linguarum. An International Journal of Foreign Language Teaching and Learning* 43 (2025): 183-198. [https://doi.org/10.30827/portalin.vi43.30409](https://doi.org/10.30827/portalin.vi43.30409).  
- Vyatkina, Nina, Hagen Hirschmann, and Felix Golcher. "Syntactic Modification at Early Stages of L2 German Writing Development: A Longitudinal Learner Corpus Study." *Journal of Second Language Writing* 29 (2015): 28-50. [https://doi.org/10.1016/j.jslw.2015.06.006](https://doi.org/10.1016/j.jslw.2015.06.006). 

---

## Notas
[^software1]: Engler, Jan Broder. tidyplots: Tidy Plots for Scientific Papers. Versión 0.3.1. Paquete de R, 2025. SWHID: [swh:1:dir:dae0a3c6add088bc0e6ff706068520dfa184304a...](swh:1:dir:dae0a3c6add088bc0e6ff706068520dfa184304a;origin=https://github.com/jbengler/tidyplots;anchor=swh:1:rev:d09543b0025dc777f09e0baaa173dc9e6dfb31d1).
[^software2]: Wickham, Hadley, Winston Chang, Lionel Henry, et al. ggplot2: Create Elegant Data Visualisations Using the Grammar of Graphics. Versión 4.0.1. Paquete de R, 2025. SWHID: [swh:1:dir:f1fb1f5cb6fbea20f5eba09a337d65b686e943ad...](swh:1:dir:f1fb1f5cb6fbea20f5eba09a337d65b686e943ad;origin=https://github.com/tidyverse/ggplot2;anchor=swh:1:rev:826de7cad6f6a640a74b4e10e3a1327b07c11824).
[^data]: Nadova, Zuzana. 2025. Juicios de aceptabilidad sobre el pretérito perfecto compuesto y el pretérito perfecto simple en hablantes nativos de español y aprendientes eslovacos, 2020. Conjunto de datos, datos_aceptabilidad.csv. Archivado por Software Heritage. [https://archive.softwareheritage.org/swh:1:cnt:5b7348f10def5c49...](https://archive.softwareheritage.org/swh:1:cnt:5b7348f10def5c49ceb3d3807645f27ae5284c6e).
[^1]: Los requisitos para usar `tidyplots` son: 1. una versión reciente de R (3.6.0 o superior), 2. una versión reciente de `ggplot2` (≥ 3.5.0), 3. tener los datos estructurados en formato *tidy*, es decir, cada variable debe tener su propia columna, cada observación debe tener su propia fila y cada valor debe tener su propia celda. Si los datos están en un formato amplio o desordenado, será necesario reformatearlos primero (por ejemplo, usando `tidyr`).
[^2]: Los esquemas de colores de `tidyplots` están disponibles en [la página oficial de tidyplots](https://perma.cc/9FTX-XXLP).
[^3]: Debido a que el modelo más complejo (`modelo1.1`) no mostró problemas de convergencia ni singularidad, también podrían reportarse los resultados de este modelo (los modelos 1.1 y 1.2 muestran que los mismos efectos e interacciones son estadísticamente significativos). La decisión de seleccionar el modelo con la estructura de los efectos aleatorios máxima, recomendada por [Barr et al. (2013)](https://doi.org/10.1016/j.jml.2012.11.001) versus mediante la selección del modelo recomendado por [Matuschek et al. (2017)](https://doi.org/10.1016/j.jml.2017.01.001) depende de varios factores: el tamaño de la muestra, la complejidad del diseño experimental, el objetivo del análisis, etc., sobre los cuales puedes leer detalladamente en los dos artículos.
[^4]: Los coeficientes del modelo se expresan en la escala de log-odds acumulados: un coeficiente positivo indica una mayor probabilidad de valoraciones más altas en la escala de aceptabilidad, y uno negativo, una mayor probabilidad de valoraciones más bajas. Por tanto, los coeficientes no representan diferencias en puntos de la escala de 1 a 7.
[^5]: En un modelo de enlace acumulativo, las medias marginales estimadas se expresan en la escala latente (log-odds), y no en puntos de la escala de 1 a 7. Estas comparaciones no dependen de la codificación de los predictores.
