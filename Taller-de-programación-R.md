# Clase 2
---
title: "Clase 2. Clases de objetos y estructuras de datos"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-02-06"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE, eval = FALSE)
```

# Objetos en R

## Asignar un valor a un objeto en R

Para asignar un valor a un objeto en R, usamos el operador de asignación.

```{r}
objeto <- 12
```

Es recomendable, al dar nombre de objetos en R, que este sea en **minúscula,** y en caso de
constar de más de una palabra, *unirlas por medio de un _*, como se muestra a continuación:

```{r}
instrumento_musical <- "trompeta"
```

## Clases de objetos en R

En R existen 5 tipos de objetos.

- Caracter
- Numérico
- Integer
- Complex
- Logical

Vamos a crear 5 objetos en R de distintas clases:
```{r}
x <- "hola" #caracter
y <- 56.2 # numerico
z <- 67L # entero
a <- 2+4i # complejo
b <- FALSE # lógico
numero_grande <- 10000
```

Imprima en la consola el objeto x. Repita para ver los demás.

Práctica 1: 

a. Cree varios objetos de distintos tipos. Déles el nombre que desee. Después imprímalos 
en la consola para ver el resultado.

```{r}
objeto_caracter <- "hola"
```

b. Para hallar el tipo de clase de un objeto en R podemos usar la función class().
Por ejemplo, class(x) nos devuelve la clase del elemento x.
Use la función class para encontrar la clase de los objetos que creó en la parte a.
para llamar al objeto se puede usar la funcion print()

```{r}
class(objeto_caracter)

```


----

# Tipos de estructuras de datos

En R, podemos almacenar nuestros objetos en distintas estructuras de datos.

## Vector

La función c() se puede usar para crear vectores de objetos, concatenándolos por medio
de una coma.

Un punto importante es que un vector puede contener solo objetos de la misma clase.

Ejemplo:

```{r}
# El siguiente es un vector numérico
numeros <- c(4,8,9)
```

En el caso de vectores numéricos, hay otras maneras de crear vectores si tienen 
una secuencia específica. Por ejemplo:

```{r}
5:12 #devuelve un vector como secuencia de números de 5 a 12.
seq(2, 10, by = 0.5) # devuelve un vector que empieza en 2 y sube de 0.5 en 0.5 hasta llegar a 10 o antes
rep(5:6, times = 3) # repite 3 veces la secuencia de 5 a 6
rep(5:6, each = 2) # repite cada número 2 veces
```

Para hallar la longitud de un vector podemos utilizar la función length(). Por ejemplo:

```{r}
length(numeros)
```


Práctica 2:

a. Cree 5 vectores de distintos tipos: numérico, caracter, integer, lógico, complejo. Pueden
ser de la longitud que usted quiera.

```{r}
fechas_de_nacimiento <- c(02,10,23,25)
nombres_mascotas  <- c("Pepito", "Loba", "Peque")
numero_entero <- c(68L,7L) # entero
complejo_1 <- c(2+4i,2+3i) # complejo
falso_verdadero <- FALSE # lógico
```

b. Use la función class() sobre los vectores que creó en la parte a para determinar 
cuál es su clase.

```{r}
class(fechas_de_nacimiento)
```

c. Supongamos que usted trata de crear un vector de tipo carácter con 3 objetos, como 
se muestra a continuación:

```{r}
vector_raro <- c("8", TRUE, 2)
```

Evalúe cuál es la clase del vector_raro. 

```{r}
class(vector_raro)
```

Tiene sentido lo que obtuvo?

d. Vamos a tratar de crear a continuación 3 vectores con elementos de distintas
clases:
```{r}
vector_1 <- c(1.7, "a") 
vector_2 <- c(TRUE, 2) 
vector_3 <- c("a", TRUE) 
```

Mire los objetos en el entorno de R y evalúe la clase de vector_1, vector_2 y vector_3,
anote el resultado con un comentario. Nota alguna regla sobre las clases de estos vectores? 
Esto en R se llama coerción implícita.

```{r}
class(vector_1) 
class(vector_2)
class(vector_3)
 #Reglas de coerción: si en el vector hay un lógico y un caracter termina siendo caracter o termina siendo numérico, es decir el lógico se adapta. 
```

e. Cree 2 vectores de tipo numéricos. Concaténelos para hacer un vector compuesto de 2 vectores.

```{r}
prueba_numero <- c(58,27,66,77,44)
prueba_numero2 <- c("hola", "bebe")
vector_grande <- c(prueba_numero,prueba_numero2)
```

---- 

#### Acceder a un elemento de un vector

Para acceder a un elemento de un vector, podemos usar [] de la siguiente manera:
```{r}
vector_nombres <- c("Maria", "Clara", "Vanessa", "Carolina", "Juliana")

# por ejemplo para acceder al elemento 3, lo que se hace es contar los objetos y decirle a R en cuál posición está ejemplo:
vector_nombres[3]
```

Podemos jugar de varias maneras para extraer elementos de un vector. Mire los
ejemplos a continuación:

```{r}
vector_nombres[-3] #devuelve todos los elementos del vector menos el 3
vector_nombres[2:4] #devuelve los elementos desde el 2 hasta el 4
vector_nombres[c(1,3)] # devuelve los elementos 1 y 3
vector_nombres[-c(4,5)] # devuelve todos los elementos excepto el 4 y el 5
```

También, podemos crear un vector vacío con la función vector().

```{r}
vector_numerico_vacio <- vector("numeric", length = 10)
```

Cree usted un vector vacío de tipo character con 7 elementos:

```{r}
vector_vacio_2 <- vector(1,2,4,5,6,7,8)

```

Práctica 3:

a. Cree un vector tipo caracter de 6 elementos, que contenga los países: Costa Rica, 
Perú, México, Brasil, Canadá, Colombia.

```{r}
paises <- 

```

b. Escriba el código que devuelve solo los países Costa Rica, Brasil y Canadá. Ojo:
puede haber más de una manera de hacer esto.

```{r}

```

c. Trate de acceder al elemento 8. Qué sucede?

```{r}

```

---- 

## Lista

Una lista es un tipo especial de vector que nos permite almacenar elementos de 
distintas clases y tamaños!

Podemos crear una lista con la función list, nos permite almacenar diferentes objetos y tamaños,puedo tener listas dentro de listas y vectores dentro de las listas:

```{r}
mi_primera_lista <- list(1, "a", TRUE, c(4,10))
```

Imprima mi_primera_lista en consola, y observe también cómo aparece en el ambiente 
de R.

Para acceder a un elemento de una lista puede usar [] o [[]]. Cuando uso sólo dos parentesis cuadrados, me devuelve una lista Por ejemplo:

```{r}
mi_primera_lista[1]
mi_primera_lista[3]

```

Observe que lo de arriba le devuelve también una lista (pregunta, cómo puede comprobar esto?).

```{r}
class(mi_primera_lista)
```

Observe qué sucede si usamos [[]] en vez de []: Obtengo elemento como vector 

```{r}
mi_primera_lista[[1]]
```

Qué tipo de objeto es el anterior? Es un vector o una lista?

```{r}

```

Práctica 4:

a. Invéntese una lista que tenga 5 elementos, en este orden: un número, un vector de 
caracteres (con 3 elementos), un integer, un lógico y un vector numérico (con 2 elementos). 
Asígnele el nombre que quiera a esa lista.

```{r}
lista_multiple <- list(1,c("a","b","c"),2L, FALSE,c(5,9))
```

b. Escriba el código para acceder al elemento vector de caracteres de la lista_multiple.

```{r}
lista_multiple[2] #Esto me devuelva una lista
lista_multiple[[2]] #Esto me devuelve un vector

```

c. Escriba el código para acceder al segundo elemento del vector de caracteres. No lo
hemos explicado, pero trate de pensar cómo podría ser ese código.

```{r}
lista_multiple[[2]][-c(1,3)] #Acceda al segundo elemento del vector y dentro del vector no me muestre ni el 1 ni 3
lista_multiple[[2]][2]
```

-----

También podemos crear una lista vacía con la función vector.

```{r}
lista_vacia <- vector("list", length = 3)
```

## Data frame

Los data.frames se utilizan para almacenar datos tabulares en R. Una de las 
características es que cada elemento del dataframe se identifica como una columna, 
y todas las columnas deben tener la misma longitud. 

Vamos a crear nuestro primer data.frame:
```{r}
mi_primer_df <- data.frame(frutas = c("pera","sandia","papaya","kiwi"), 
                           inventario = c(T, T, F, F))
```

Imprímalo en consola para ver el dataframe que acaba de crear.

Para determinar el número de filas que tiene un data.frame en R, podemos usar la función
nrow(). Similarmente, para determinar el número de columnas, podemos usar ncol().

Hagamos las pruebas:
```{r}
nrow(mi_primer_df) # esto me da el número de filas del data.frame
ncol(mi_primer_df) # esto me da el número de columnas del data.frame
```

Otra cosa que podemos hacer en R es acceder a los nombres de las columnas y de las
filas del data frame. Esto podemos hacerlo con las funciones colnames() y rownames().
Veamos un ejemplo.

```{r}
rownames(mi_primer_df) # esto me da los nombres de las filas
colnames(mi_primer_df) # esto me da los nombres de las columnas
```

Si queremos cambiar los nombres de las columnas o de las filas del data.frame 
podríamos hacerlo de la siguiente manera:

```{r}
colnames(mi_primer_df) <- c("Frutas", "Inventario") #cambiando los nombres de las columnas
```

Imprima de nuevo en consola a mi_primer_df para ver la diferencia.


### Acceder a una columna de un data.frame

Para acceder a una columna de un data.frame podemos hacerlo de varias maneras. Una,
es indicando el número de la columna entre paréntesis cuadrados, como se ve a continuación:

```{r}
mi_primer_df[2] # esto nos da la segunda columna del df, y nos devuelve un df
```

Ahora trate usted de obtener la quinta columna del data.frame anterior. Qué sucede?

```{r}

```

Observe qué pasa si usamos paréntesis cuadrados dobles en vez de simples:

```{r}
mi_primer_df[[2]] # esto nos da la segunda columna del df, y nos devuelve un vector
```

Otra manera de acceder a un df es por medio del nombre de la siguiente manera:

```{r}
mi_primer_df$Frutas
```

Pregunta: qué tipo de objeto estamos recibiendo en el ejemplo anterior? Una lista, 
un data.frame o un vector?

### Acceder a una fila de un data.frame

Para acceder a una fila de un data.frame podemos hacerlo de la siguiente manera:

```{r}
mi_primer_df[3,] # esto nos da la tercera fila del df, siempre devuelve un vector
```

En la sintaxis [a,b], a indica el número de fila y b indica el número de columna.

Puede adivinar cómo sería para acceder al elemento que está en la tercera fila y 
la segunda columna del data.frame?

```{r}

```

Práctica 6:

a. Cree un data frame que tenga 3 columnas y 4 filas. La primera columna se llama Nombre, 
la segunda columna se llama Apellido y la tercer columna se llama Edad. Las 2 primeras
deben ser tipo caracter, mientras que la última debe ser numérica. El contenido y el nombre
del data.frame queda a su imaginación!

```{r}

```

b. Use las funciones nrow y ncol para corroborar el número de filas y columnas del
data frame que acaba de crear.

```{r}

```

c. Suponga que ahora, usted quiere cambiar los nombres de las columnas del data frame 
que ha creado, porque les quiere llamar nombres, apellidos, y edad. Escriba el código
para lograr esto.

```{r}

```

d. Escriba el código para acceder a la edad de la persona que se encuentra en la fila 4 
del data.frame.

```{r}

```

---

### Modificar el contenido de data.frame con cbind y rbind

Por último, supongamos que queremos añadir una columna adicional a un data.frame que
hemos creado previamente. Para hacerlo, podemos utilizar la función cbind().

Veamos un ejemplo:

```{r}
color_favorito <- c("verde", "azul", "amarillo", "rosa")

cbind(mi_primer_df, color_favorito)
```

Si imprime mi_primer_df, observará que los cambios no han sido asignados al data.frame.
Observe que, si queremos añadir estos cambios a mi_primer_df, debemos asignar
el valor correspondiente:

```{r}
mi_primer_df <- cbind(mi_primer_df, color_favorito)
```

De manera equivalente, podemos añadir una fila utilizando la función rbind:

```{r}
nuevo_producto <- c("fresa", F) 

mi_primer_df <- rbind(mi_primer_df, nuevo_producto) #añade fila al data frame mi_primer_df
```


## Listar o remover un objeto de la memoria

Para listar objetos que están en la memoria, podemos hacerlo usando la función ls():

```{r}
ls()
```

Para remover un objeto de la memoria de R, podemos usar la función rm, como se 
muestra a continuación:

```{r}
rm(mi_primera_lista) #borra el objeto mi_primera_lista del entorno
```

También podemos removerlos todos, si quisiéramos

```{r}
rm(list = ls())
```

--

Excelente trabajo! Hoy aprendió sobre las distintas clases de objetos en R, así
como algunas de las estructuras de datos más importantes. Ahora, lo que queda es
practicar!

# Clase # 3

---
title: "Clase 3. Estructuras de datos y operadores"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-02-06"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE, eval = FALSE)
library(datasets)
library(dplyr)
```

## Operadores matemáticos en R

En R podemos realizar operaciones matemáticas. Por ejemplo:
```{r}
100 + 7 # suma

400 - 40 # resta

5 * 7 # multiplicación

100 / 45 # división

3 ^ 2 # potencia
```

Podemos realizar las operaciones sobre objetos tal como se ve a continuación:

```{r}
ventas_arroz <- 245000
ventas_totales <- 900000

proporcion_ventas_arroz <- ventas_arroz/ventas_totales
porcentaje_ventas_arroz <- proporcion_ventas_arroz * 100
```

Incluso podemos realizar las operaciones sobre vectores. Suponga que tenemos 4
cajas con 
---
```{r}
vector_1 <- c(2, 4, 6, 8)
vector_2 <- c(1, 1, 1, 1)

total <- vector_1 + vector_2
total
```

Pregunta: qué longitud tiene el vector total?

```{r}
length(total)
```

Una función muy útil es la función sum. Esta nos permite sumar todos los elementos
de un vector. Por ejemplo:

```{r}
sum(vector_1) # suma 2 + 4 + 6 + 8
```

Ejercicio: cuál es la suma del vector total?

```{r}
sum(total)
```

## Valores faltantes (NA)

Cuando trabajemos con datos reales, veremos que muchas veces habrá valores faltantes
o valores indeterminados. En R, estos se representan por medio de un NA.

Veamos un ejemplo:

Suponga que queremos crear una tabla que informe sobre la cantidad de frutas vendidas
por un supermercado en el mes de enero y febrero. Solicitamos la información, pero para el caso 
de la sandía, nos dicen que no hay datos sobre las ventas de enero. Podríamos representar esta 
información por medio del siguiente data frame:

```{r}
ventas_frutas <- data.frame(frutas = c("Pera", "Manzana", "Papaya", "Sandia"),
                            enero = c(1200, 780, 3150, NA),
                            febrero = c(1200, 1500, 2490, 180))
```

Imprima el data frame en consola para ver la tabla que acaba de crear.

El NA es la manera de representar en R que no hay información o que el elemento es
indeterminado.

Tip: Para visualizar el data frame, también puede escribir en consola View(ventas_frutas):

```{r}
View(ventas_frutas)
```


## Cómo evaluar clases de objetos

Hemos aprendido acerca de los distintas clases de objetos en R. Podemos evaluar
explícitamente si un objeto pertenece a una clase de la siguiente manera:

```{r}
frase_del_dia <- "Hoy será un gran día"

is.character(frase_del_dia) # evalúa si el objeto es caracter
is.numeric(frase_del_dia) # evalúa si el objeto es numérico
is.integer(frase_del_dia) # evalúa si el objeto es integer
is.logical(frase_del_dia) # evalúa si el objeto es lógico
is.na(frase_del_dia) # evalúa si el objeto es NA
```

## Coerción explícita

Si queremos transformar un objeto de un tipo a otro, podemos hacerlo por medio de 
las siguientes funciones:

as.character() # transforma un objeto a tipo caracter
as.logical() # transforma un objeto a tipo lógico
as.integer() # transforma un objeto a tipo integer
as.numeric() # transforma un objeto a tipo numérico

Ejemplo:

Supongamos que tenemos un objeto como se muestra a continuación:

```{r}
cantidad_de_meses <- "12"
```

Observe qué pasa si usted trata de sumarle 8 a este objeto:

```{r}
cantidad_de_meses + 8
```

Hay un error! Esto es porque estamos tratando de sumar un numérico con un carácter,
lo cual no es permitido hacer.

En ocasiones puede ser necesario que transformemos un objeto de uno a otro tipo.
Por ejemplo, en este caso nos serviría transformar el objeto de tipo caracter a numérico,
lo cual podríamos hacer así:

```{r}
cantidad_de_meses <- as.numeric(cantidad_de_meses)
```

Ahora, tratemos de repetir la operación que intentamos antes:

```{r}
cantidad_de_meses + 8
```

Bingo! Aprendimos cómo transformar objetos de un tipo a otro.

## Operaciones con NA

Hay que tener especial cuidado cuando realizamos operaciones obre objetos que
contienen NA.

Veamos un ejemplo. Suponga que tenemos el siguiente vector:

```{r}
notas_clase <- c(90, 85, 70, 100, NA)
```

Podemos realizar distintas operaciones sobre este. Por ejemplo, tal vez quisiéramos
la suma de los elementos. Como aprendimos antes, eso lo haríamos así:

```{r}
sum(notas_clase)
```

Oh no! Obtuvimos un NA como resultado! Esto es algo muy común en R con lo que debemos
aprender a lidiar. Para aplicar la operación sum sobre el vector, e ignorar los elementos
que son NA, lo hacemos indicando na.rm = TRUE, de la siguiente manera:

```{r}
sum(notas_clase, na.rm = TRUE)
```

Práctica.

Use la función mean() para sacar el promedio de notas del vector notas_clase:

```{r}
mean(notas_clase,na_m = TRUE)
```

## Operadores relacionales

Los operadores relacionales nos permiten comparar cantidades en R. Los operadores 
lógicos disponibles en R son:

```{r}
<
>
==
!=
>=
<=
```

Veamos algunos ejemplos sobre cómo utilizar estos operadores:

Vamos a utilizar un dataset de la librería datasets llamado airquality
```{r}
airquality
```

Ejercicio:

Recuerdan cómo obtener el nombre de las columnas de un dataset en R?

```{r}

```

Suponga que ahora queremos empezar a hacer por ejemplo, filtros sobre estos datos.
Podemos hacerlo utilizando la función filter() de dplyr.

Si queremos por ejemplo, filtrar del dataset airquality para obtener solo aquellos
datos en donde la variable Ozone sea mayor a 20, lo haríamos así:

```{r}
filter(airquality, Ozone > 20)
```

Podríamos también querer filtrar aquellos datos para los cuales la Temperatura (Temp)
fue igual a 70 por ejemplo. Eso lo haríamos así:

```{r}
temperatura_igual_70 <- filter(airquality, Temp == 70)
```

Si quisiéramos filtrar aquellos datos para los cuales el día del mes es difente a 24,
podemos hacerlo así:

```{r}
filter(airquality, Day != 24)
```

Práctica

a. Filtre las filas del dataset airquality para obtener solo aquellas cuyo valor 
de ozono (Ozone) es menor o igual a 20. Asigne estos resultados a un objeto que se
llama ozono_menor_veinte.

```{r}

```

b. Cómo podemos contar el número de filas que obtuvo en la parte a, con código?

```{r}

```

c. Encuentre el número de filas para las cuales el viento (Wind) es mayor a 10.2.

```{r}

```


## Operadores lógicos

Los operadores lógicos en R nos permiten hacer otro tipo de operaciones sobre los
datos. Algunos operadores lógicos en R son:

& (que significa y), y | (que significa o), 
```{r}
& # significa y
| # significa o
! # significa no
```

Por ejemplo, supongamos que para airquality queremos filtrar los resultados para 
los cuales la radiación solar (Solar.R) fue mayor a 180 en el mes (Month) de mayo.
Con código escribiríamos esto así:

```{r}
filter(airquality, Solar.R > 180 & Month == 5)
```

Si, quisiéramos por ejemplo, filtrar aquellos datos donde la temperatura sea 
menor a 65 o el viento sea mayor a 10, podríamos hacerlo así:

```{r}
filter(airquality, Temp <= 65 | Wind > 10)
```

Es común que a veces queramos filtrar datos para los cuales algún valor NO es NA.
En R esto se hace de la siguiente manera:
```{r}
filter(airquality, !is.na(Ozone))
```

Práctica.

a. Encuentre el número de observaciones del dataset airquality para las cuales
la temperatura fue menor o igual a 81 en el mes de setiembre.

```{r}
filter(airquality,Temp <= 81 & Month =="9")

```

b. Encuentre el número de observaciones del dataset airquality para las cuales
la temperatura fue mayor a 65 pero menor a 87.

```{r}
filter(airquality,Temp > 65 & Temp <87)
#108

```

c. Encuentre el número de observaciones del dataset airquality para las cuales
la variable Solar.R no es NA, y además el valor de Ozone es mayor o igual a 90.

```{r}
filter(airquality, !is.na(Solar.R) & Ozone >= 90)

```


# Clase #4

---
title: "Clase 4. Introducción a Rmarkdown"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-02-21"
output: html_document
params:
   persona: "María"
   fecha_nacimiento: 31-12-2000
   mes: "mayo"
editor_options: 
  markdown: 
    wrap: 72
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE) # esto nos permite definir la configuración
                                  # por defecto para todos los chunks

library(datasets)
library(knitr)

# En caso de no contar con el paquete tinytex:
#install.packages(“tinytex”) 
#tinytex::install_tinytex()
```

# Este es un título de nivel 1

## Este es un título de nivel 2

### Este es un título de nivel 3

Esto es un documento de Rmarkdown.

Podemos añadir negritas rodeando una palabra o frase con dobles
**asteriscos antes y después**. Podemos añadir cursivas utilizando un
solo asterisco, por ejemplo: *esto está en cursiva*.

Ya sabemos que podemos incluir código en los archivos Rmarkdown. Por
ejemplo:

```{r}
numero_aleatorio <- 87
```

También podemos hacer evaluar código R abriendo comillas invertidas y
colocando la letra r al inicio. Por ejemplo, `r numero_aleatorio * 100`
es el resultado de multiplicar numero_aleatorio \* 100.

## Opciones para los chunks.

En nuestro documento Rmarkdown, podemos integrar texto con código,
utilizando los chunks.

Algunas de las opciones disponibles para los Chunks son las siguientes:

-   include = FALSE evita que el código y los resultados aparezcan en el
    archivo terminado. R Markdown aún ejecuta el código en el chunk y
    los resultados pueden ser utilizados por otros fragmentos.

-   echo = FALSE evita que el código, pero no los resultados, aparezcan
    en el archivo terminado. Esta es una forma útil de insertar plots.

-   message = FALSE evita que los mensajes generados por el código
    aparezcan en el archivo terminado.

-   warning = FALSE evita que las advertencias generadas por el código
    aparezcan en el terminado.

-   eval = FALSE evita que se evalúe el código dentro del chunk.

```{r cars, echo=FALSE}
summary(cars)
```

## Práctica

a)  Experimente con el siguiente chunk, cambiando echo = FALSE. Anote lo
    que pasa.

```{r pressure}
echo =
plot(pressure)
```

b)  Al chunk anterior, colóquele la opción eval = FALSE. Qué sucede?

c)  Si al chunk pressure le coloca además la opción echo = FALSE, qué
    sucede?

## Crear un hipervínculo.

Para añadir un hipervínculo en nuestros archivos de Rmarkdown,
utilizamos de la siguiente manera.

[Este](https://posit.co/) es el link de Posit, la empresa antes llamada
RStudio.

## Crear citas dentro del texto

Podemos crear una cita de la siguiente manera:

> Un país, una civilización se puede juzgar por la forma en que trata a
> sus animales. --- Mahatma Gandhi

## Aprender a insertar una imagen

Vamos a ahora a aprender a insertar una imagen en nuestro documento.

A continuación insertamos la imagen de una mariposa.

Ejercicio:

Use el editor visual para ajustar fácilmente el tamaño de la imagen de
arriba.

![](sesion4_mariposa.jpeg)

## Crear una tabla.

Existen varias maneras para crear tablas en Rmarkdown. Si necesitamos
crear una a mano, podemos hacerlo de la siguiente manera:

| Una  | Tabla |
|------|-------|
| hola | hola2 |

## Uso de parámetros

Otra de las funcionalidades de los archivos de Rmarkdown es el poder
usar parámetros para generar informes dinámicos. Suponga que usted
trabaja para una empresa en la que todos los meses debe crear un informe
que tiene la misma estructura, pero que cambia en algún detalle, como
nombre o mes. Podemos utilizar la opción de params en un Rmarkdown para
preparar nuestros informes y que sean fácilmente ajustables.

Para acceder al valor de un param se hace por medio de param\$ como se
ve a continuación:

```{r}

```


Ejemplo:

La persona `r params$persona` con fecha de nacimiento
`r params$fecha_nacimiento` hizo la solicitud en el mes de
`r params$mes`.

## Práctica

Recree acá el texto de práctica.

## Lista de capítulos

Urganda la **desconocida**

*Amadís* de Gaula a Don Quijote de la Mancha 

Don *Belianís* de Grecia a Don Quijote de la Mancha

### Más capítulos

| La señora Oriana | A Dulcinea del Toboso|
|-------------------|----------------------|
| Gandalín | escudero de Amadís de Gaula|
| Sancho Panza | escudero de don Quijote|

* Del donoso, poeta entreverado
* a Sancho Panza y Rocinante 
* A rocinante




# Clase # 5

---
title: "Estructura de control de flujo y funciones"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-02-28"
output: html_document
editor_options: 
  chunk_output_type: console
---


```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(dplyr)       # Manipulación de datos
library(stringr) # Manipulacion de caracteres

```

# Funciones en R

Existen muchísimas funciones que R nos proporciona para realizar nuestros análisis.
Algunas muy comunes son por ejemplo mean(), max(), sum(), paste(). 

Si queremos ver la ayuda de cómo utiliza una función, podemos hacerlo colocando en
consola un ? antes del nombre de la función.

## seq
```{r}
# Ver la ayuda de una función
?seq #busca la ayuda de la función sq
??seq #busca todo lo que tenga seq en su documentación

# Construir una secuencia de números
seq(2, 8)
```

## mean
```{r}
# Sacar el promedio de varios números
?mean
mean(c(1,5,10))
mean(seq(2,8))
```

## paste
```{r}
# Concatenar caracteres
?paste

paste("Hola", "María")
paste("Hola", "María", sep = "-")
paste("Hola", "María", sep = "")
paste0("Hola", "María") # es lo mismo que paste("Hola", "María", sep = "")

persona <- "María"
color <- "verde"
paste("El color favorito de", persona, "es el", color)
```

## str_to_upper
```{r}
# Pasar a mayúscula una cadena de caracteres
?str_to_upper
str_to_upper("María")
```

Las de arriba son solo algunas de las funciones a las que podemos acceder instalando
librerías de R. Existen muchísimas más.

## Construir nuestra propia función en R

En ocasiones, podemos querer hacer tal vez algo muy específico que ninguna función
de R hace por nosotros, y que tal vez necesitamos varias veces en nuestro flujo de
trabajo. El esqueleto de una función se ve así:

```{r}
una_funcion <- function(){
  # esta es una funcion vacio
}
```

Si evaluamos la función:
```{r}
una_funcion
  
```

Construyamos ahora otra función muy sencilla. Una función que dice "Hola mundo":

```{r}
saluda <- function(){
  
  print("Hola mundo")
}
```

Muy comúnmente, queremos que nuestras funciones reciban algún parámetro y actúen sobre
este. Para ejemplificarlo, vamos a crear la función di_hola:

```{r}
di_hola <- function(nombre){
  
  paste0("Hola ", nombre, "!")
}
```

Evalúe la función di_hola con su nombre:

```{r}
di_hola("Juliana")

```

Si llamamos la función di_hola sin indicarle ningún argumento, obtendremos un error. 
Para evitar este error podemos añadir argumentos "por defecto" para cuando llamamos 
la función:

```{r}
di_hola <- function(nombre = "María"){
  
  paste0("Hola", nombre, "!")
}
```

Ejercicio

Evalúe la función di_hola sin ningún parámetro:

```{r}
di_hola()
```

Evalúe la función di_hola con su nombre:

```{r}
di_hola("Juliana")

```

Por defecto, las funciones en R devuelven la última línea. También podemos decirle 
explícitamente lo que queremos que la función devuelva con return:

```{r}
di_hola2 <- function(nombre = "María"){
  
  nombre_en_mayuscula <- str_to_upper(nombre)
  saludo <- paste0("Hola ", nombre_en_mayuscula, "!")
  return(saludo) #es lo mismo que solo poner saludo
}
```

Evalúe la función di_hola2 con su nombre:
```{r}
di_hola2("Juliana")
```

Importante:

Los objetos que se crean adentro de una función solo son accesibles dentro de la función.
Esto se llama el ámbito de las variables. Por ejemplo en di_hola_2, asignamos al 
objeto saludo unvalor, sin embargo, si tratamos de acceder a ese valor desde fuera de la función, no será posible:

```{r}

```

## Práctica

a) Cree una función que reciba 3 parámetros y los concatene uno al otro por medio
de un guión. Por ejemplo, si se recibe "a","b" y "c", debe devolver "a-b-c".

```{r}
concatena_caracteres <- function(palabra1, palabra2, palabra3) {
  pates(palabra1,palabra2,palabra3, sep = "-")
}
```

b) Cree una función llamada divide_numeros reciba como parámetros 2 números a y b, 
y que calcule el resultado de a / b. La función debe devolver el resultado imprimiendo 
en consola la frase "El resultado de dividir a entre b es a/b". Por ejemplo, si 
evaluamos divide_numeros(80,4) debe devolver "El resultado de dividir 80 entre 4 es 20".

```{r}
divide_numeros <- function(a, b){
  resultado <- a/b
  paste("El resultado de dividir", a, "entre", b, "es", resultado)
  
}
```

```{r}
divide_numeros(80,4)
```

#Siempre que uno necesite unir o pegar 2 cosas
# Estructuras de control de flujo

Es importante que sepamos que las estructuras de control de flujo en R nos permiten 
controlar la ejecución de nuestro código y su flujo lógico. Algunas son if, else, 
for. Veamos algunas de ellas:

## if
La condición if nos permite ejecutar código si una condición es verdadera. Por
ejemplo, suponga que queremos crear una función que diga hola solo si el nombre
de la persona es Albert.

```{r}
di_hola_albert <- function(nombre){
  if (nombre == "Albert") {
    paste0("Hola ", nombre, "!")
  }
}
```

Ejercicio. Evalúe la función di_hola_albert para varios nombres:

```{r}
di_hola_albert("Susana")
di_hola_albert("Albert")
```

## if/else

La condición if/else se utiliza para tomar decisiones en nuestro código. Si una condición es verdadera, se ejecuta un bloque de código, y si no lo es, se ejecuta un bloque de código diferente. Por ejemplo:

```{r}
di_hola_albert2 <- function(nombre){
  if (nombre == "Albert") {
    saludo <- paste0("Hola ", nombre, "!")
  } else {
    saludo <- "No er0es Albert"
  }
return(resultado)
}
```

Evaluemos la función di_hola_albert2 con varios nombres:

```{r}
di_hola_albert2("Sandra")
di_hola_albert2("Albert")
```
#tener cuidado con las llaves
## for

Esta estructura se utiliza para ejecutar un bloque de código varias veces. Veamos
el siguiente ejemplo:

```{r}
for (numero in c(1,2,3,4,5,6,7)) {
  print(numero)
}
```
#Función para repetir la función n veces
Otra manera más sencilla de escribir lo de arriba sería:

```{r}
for (numero in seq(7)) {
  print(numero)
}
```
#la función seq lo que hacía es 
Otros ejemplos

Práctica

Vamos a crear una función que reciba como parámetro un número n, y un nombre, y que 
imprima un saludo a la persona n veces. Por ejemplo si la función recibe n = 3 y 
nombre = "Susana", debe imprimir 3 veces "Hola Susana".

```{r}
repite_saludo <- function(nombre, n) {
  for(numero in seq(n)) {
    print(paste("Hola",nombre))
  }
  
}

```
#Aqupi vamos a hacer una función con varios argumentos. En la seq tiene que ir las veces que quiero que se repita la función.
Recibe dos aregumentos el numero y el nombre. 
Para que no quede pegado al paste se le quita el 0
la palabra "numero" después del for no es relevante.

#para limpiar la consola se le da esc.
Evalúe la función creada

```{r}
repite_saludo("Juli",15)

```

# Otra manera de utilizar funciones

En ocasiones, cuando hay funciones que nos son muy útiles podemos querer escribirlas
y documentarlas por aparte. Las funciones que creamos usualmente las guardamos en
una carpeta llamada R dentro en nuestro directorio de trabajo. Vamos a crear una 
carpeta que se llame R y adentro crearemos un script de R. Crearemos una función
que calcule el porcentaje de un número arbitrario solo si el número es menor que 
1000.

Ejercicio guiado. Cuano nosotros queremos crear funciones y luego reutilizarlas, lo que tenemos que hacer es crear una carpeta que se llama R. En blank file le agregamos el nombre representativo que tenga allí adentro. Archivo .r es puro código.
La última linea de una función es lo que me devuelve "return"
Para calcular una función en R. Se utiliza Source

a) Usted necesita crear una función que reciba como parámetro un monto. La función 
debe llamarse calcula_iva, y debe devolver el porcentaje del monto de acuerdo a las
siguientes reglas:

- Si el monto es menor a 100 000, debe devolver el 13% del monto.
- Si el monto es mayor o igual a 100 000, debe devolver el 15% del monto.

Cree una carpeta de R, y adentro un Rscript que se llama por ejemplo funciones_iva.
Escriba dentro la función calcula_iva.


 #Proyectos es una manera para organizar el espacio de trabajo.Hace mas facil el llamado de funciones, scripts, etc...
 .r son código
 rmarkdown: es una función que permite integrar código y texto
b) Para que la función esté disponible en el entorno global, debemos cargar la función
que hay en el script de la siguiente manera:

```{r}
source("R/funciones_iva.R")
```

c) Evaluemos la función calcula iva para 50000.
```{r}
calcula_iva(50000)
```

d) Evaluemos la función calcula iva para 300000.
```{r}
calcula_iva(300000)
```

# Clase #6

---
title: "Sesión 6 Lectura y manejo de datos"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-03-04"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(readr)
library(readxl)
library(dplyr)
```

# Lectura de datos en R

Existen diversas librerías en R que nos pueden ayudar a cargar los datos desde 
distintos tipos de documentos. Entre las más utilizadas tenemos readr y readxl.
Veamos algunos casos de uso.

## Leer .xlsx

Para leer archivos de excel, podemos usar por ejemplo la función read_excel de la 
librería readxl.

Un punto importante es que para brindar la ruta en la que se encuentra el archivo
que queremos leer, debemos saber cuál es nuestro directorio de trabajo. Si trabajas 
dentro de un proyecto, el directorio de trabajo es el lugar donde se encuentra el archivo
.Rproj. Para encontrar tu directorio de trabajo, puedes escribir esto en consola:

```{r}
getwd() #
```

Si tienes tu archivo en una carpeta llamada datos en tu directorio de trabajo, 
podrías cargar el archivo de la siguiente manera:

```{r}
datos_salud <- read_excel("datos/salud.xlsx") # Lee los datos de excel y los carga a R
glimpse(datos_salud) # glimpse es una función de dplyr para dar un vistazo rápido a los datos
```
#readexcel es para que literalmente lea el excel
Por defecto al leer los datos de esta manera sin indicar ningún parámetro adicional, 
se tomará la primera línea del archivo como los nombres de las columnas del dataset.

Los datos mostrados contienen la cantidad de personas diagnosticadas con cierta 
enfermedad por año y según si son menores o mayores a 17 años.

Ejercicio:

Cuáles son los nombres de las columnas del dataset datos_salud?
```{r}
colnames(datos_salud)
```
#podemos hacerlo con un colnames

Pregunta:

Cuál es la clase de los datos de la columna `edad 0-17` ?

R/ Tipo double

## Leer .csv 
#Esto lo hacemos con un glimpsey dice <> eso es la clase de datos

Otro tipo de archivo muy común es el csv. Para leer csv podemos usar la librería
read_csv de readr:

```{r}
salud_base <- read_csv("datos/salud.csv") #Lee los datos de csv y los carga a R
glimpse(salud_base)
```
#glimpse nos resume como se ven los datos 
Práctica guiada.

1. Suponga que le encargaron la tarea de leer un archivo que contiene 2 columnas: una
llamada categoría y la otra valor, los datos vienen en un archivo llamado clasificacion.csv.

a. Cargue los datos y visualícelos con un glimpse.

```{r}
datos_clasificación <- read.csv("datos/clasificacion.csv")
```

b. Cuáles son los nombres de las columnas del dataset anterior?

```{r}
colnames(datos_prueba)
```

c. Observe que los nombres correctos de las columnas vienen en este caso en la segunda fila
y no en la primera fila. Para saltar la primera fila, podemos hacerlo por medio del 
argumento skip al leer los datos. Veamos:

```{r}
datos_prueba <- read_csv("datos/clasificacion.csv", skip = 1) # skip nos permite saltar las filas que queramos
glimpse(datos_prueba)
```
#la función skip me permite saltarme la primera fila si le doy 1, la primera fila, si le doy 5 me salto las primeras 5 filas.
R se puede encargar de cargar los datos dando click derecho en el data set en la opción de import data set.

d. De qué clase son las columnas categoria y valor?
```{r}
glimpse(datos_de_clasificacion)

#los datos son de categoría chr y dbl
```
# Doma de datos con dplyr

Una vez hemos cargado los datos en nuestro entorno de R, podemos empezar a realizar 
análisis y cosas interesantes. Una de las librerías más utilizadas para realizar doma de
datos es dplyr. 

## Seleccionar columnas con dplyr.

Para seleccionar columnas en dplyr, podemos utilizar la función select. Por ejemplo,
supongamos que queremos seleccionar la columna anio de los datos_salud. Lo podemos
hacer así:

```{r}
select(datos_salud, anio)
```

### Uso del pipe

En R, una manera de trabajar muy recomendada es el uso del "pipe". El pipe nos sirve
para mejorar la legibilidad de nuestro código y nos ayuda a organizar las transformaciones
que hacemos a un conjunto de datos.

El pipe lo representamos por medio del símbolo |> . Para corroborar que lo tiene correctamente
configurado, debe ir al menú, Tools, Global Options, Code y elegir la opción "Use native pipe operator". 

Veamos un ejemplo del uso del pipe. Ya vimos una manera de seleccionar una columna en 
dplyr con el verbo select. Otra manera de escribir ese código es la siguiente:

```{r}
datos_salud |> 
  select(anio)
```

## Rename

Con dplyr, podemos renombrar columnas de una manera sencilla. Para ello, podemos 
usar la función rename.

Ejercicio rápido: Busque la ayuda de la función rename.

```{r}

```

Suponga que queremos renombrar las columnas del dataframe datos_salud. Vamos a renombrar
las columnas para que sean "codigo_pais", "anyo", "menor_a_17", "mayor_a_17" respectivamente.
Lo haríamos así:

```{r}
datos_salud <- datos_salud |> 
  rename("codigo_pais" = "Codigo iso3",
         "anyo" = "anio",
         "menor_igual_a_17" = "edad 0-17", 
         "mayor_a_17" = "edad 18-adelante")
```

Use un glimpse para ver que las columnas fueron renombradas adecuadamente:

```{r}
glimpse(datos_salud)
```

## Filter

Ya sabemos cómo filtrar con dplyr, pero ahora lo haremos usando el pipe. Si queremos
filtrar los datos salud para obtener solo aquellos en donde el Codigo iso3 es, por ejemplo
CUB (codigo para Cuba), lo haríamos así:

```{r}
datos_salud |> 
  filter(codigo_pais == "CUB")
```

Práctica.

a) Escriba el código para seleccionar las columnas "menor_igual_a_17" y "mayor_a_17".

```{r}

```

b) Cuál es la clase de la columna menor_a_17? Cuál es la clase de la columna mayor_a_17?

```{r}

```

c) Escriba el código para filtrar de datos_salud, para obtener aquellas filas en donde
el codigo_pais sea "ALB" o que el año sea del 2010 en adelante:

```{r}

```

## Mutate

En ocasiones, es de mucha utilidad poder aplicar transformaciones a los datos que tenemos
en nuestro dataframe. Para transformar o crear columnas, podemos usar la función mutate.

Por ejemplo, suponga que queremos sumar la totalidad de personas que fueron diagnosticadas
con la enfermedad para cada fila de nuestro conjunto de datos. Antes de poder lograr esto, 
debemos sin embargo transformar la columna "mayor_a_17" para que sea de tipo double.

Eso lo podemos hacer de la siguiente manera:

```{r}
datos_salud_transformado <- datos_salud |> 
  mutate(mayor_a_17 = as.double(mayor_a_17))
```

Use un glimpse() para confirmar que la clase de la columna fue transformada correctamente:

```{r}
glimpse(datos_salud_transformado)
```

Observe que 

```{r}
datos_salud_transformado
```

Podríamos querer crear una nueva columna que se llama "total_personas" que nos indique
la suma de las columnas menor_igual_a_17 y mayor_a_17. Eso lo podemos hacer así:

```{r}
datos_salud_con_total <- datos_salud_transformado |> 
  mutate(total_personas = menor_igual_a_17 + mayor_a_17)
```

Excelente! Hoy hemos aprendido cómo cargar datos en R, y el uso de las funciones
select, rename y mutate de dplyr.

Práctica

1. Al dataframe datos_salud_con_total añada una nueva columna llamada porcentaje_menor_17
que indique el porcentaje de personas con edad menor o igual a 17 que fueron diagnosticadas 
con la enfermedad para cada fila. Pista: Acá debe usar el mutate.

```{r}

```

2. Cree una nueva columna llamada porcentaje_mayor_17 que indique el porcentaje de 
personas con edad mayor a 17 que fueron diagnosticadas con la enfermedad.

```{r}

```

3. Cree una nueva columna que se llame porcentaje_total en donde sume porcentaje_menor_17
con porcentaje_mayor_17. 

```{r}

```


# Clase # 7


---
title: "Sesión 7 Manejo de datos (continuación)"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-03-14"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(readr)
library(readxl)
library(dplyr)
library(janitor)
library(stringr)
```

# Lectura de datos en R

Vamos a utilizar los datos salud.xlsx que empezamos a utilizar la semana pasada:

```{r}
datos_salud <- read_excel("datos/salud.xlsx") # Lee los datos de excel y los carga a R
glimpse(datos_salud) # glimpse es una función de dplyr para dar un vistazo rápido a los datos
```

Los datos mostrados contienen la cantidad de personas diagnosticadas con cierta 
enfermedad por año y según si son menores o mayores a 17 años.

# Doma de datos con dplyr

Una vez hemos cargado los datos en nuestro entorno de R, podemos empezar a realizar 
análisis y cosas interesantes. Una de las librerías más utilizadas para realizar doma de
datos es dplyr. 

## Seleccionar columnas con dplyr.

Para seleccionar columnas en dplyr, podemos utilizar la función select. Por ejemplo,
supongamos que queremos seleccionar la columna anio de los datos_salud. Lo podemos
hacer así:

```{r}
select(datos_salud, anio)
```

### Uso del pipe

En R, una manera de trabajar muy recomendada es el uso del "pipe". El pipe nos sirve
para mejorar la legibilidad de nuestro código y nos ayuda a organizar las transformaciones
que hacemos a un conjunto de datos.

El pipe lo representamos por medio del símbolo |> . Para corroborar que lo tiene correctamente
configurado, debe ir al menú, Tools, Global Options, Code y elegir la opción "Use native pipe operator". 

Veamos un ejemplo del uso del pipe. Ya vimos una manera de seleccionar una columna en 
dplyr con el verbo select. Otra manera de escribir ese código es la siguiente:

```{r}
datos_salud |> 
  select(anio)
```


#esto es para seleccionar todas laas columnas excepto las que estén adentro del vector 
```{r} 
datos_salud |> 
  select(-c(anio, 'Codigo iso3'))
```


Práctica 1. 

1. Seleccione las variables anio y `Codigo iso3`

```{r}
datos_salud |> 
  select(anio,'Codigo iso3') #Cuando una columna tiene espacios hay que colocarle las comillas solas 
```

2. Seleccione todas las columnas excepto la columna anio.
#Para escluir la columna le pongo un menos.
```{r}
datos_salud |> 
 select(-anio)
```

3. Seleccione todas las columnas excepto la columna anio, y guarde los resultados
en un dataframe que se llame datos_sin_anio

```{r}
datos_sin_anio <- datos_salud |> 
  select(-anio)
```

## Rename

Con dplyr, podemos renombrar columnas de una manera sencilla. Para ello, podemos 
usar la función rename.

Ejercicio rápido: Busque la ayuda de la función rename.
Izquierda nombre nuevo 
Derech nombre nuevo 


```{r}
datos_salud <- datos_salud |> 
  rename("codigo_pais" = "Codigo iso3",
        "anyo" = "anio",
        "menor_igual_a_17" = "edad 0-17",
        "mayor_a_17" = "edad 18-adelante")
```

Suponga que queremos renombrar las columnas del dataframe datos_salud. Vamos a renombrar
las columnas para que sean "codigo_pais", "anyo", "menor_a_17", "mayor_a_17" respectivamente.
Lo haríamos así:

```{r}
datos_salud <- datos_salud |> 
  rename("codigo_pais" = "Codigo iso3",
         "anyo" = "anio",
         "menor_igual_a_17" = "edad 0-17", 
         "mayor_a_17" = "edad 18-adelante")
```

Use un glimpse para ver que las columnas fueron renombradas adecuadamente:

```{r}
glimpse(datos_salud)
```

## Filter

Ya sabemos cómo filtrar con dplyr, pero ahora lo haremos usando el pipe. Si queremos
filtrar los datos salud para obtener solo aquellos en donde el Codigo iso3 es, por ejemplo
CUB (codigo para Cuba), lo haríamos así:

```{r}
datos_salud |> 
  filter(codigo_pais == "CUB")
```

Para filtrar, podemos usar los operadores lógicos y relaciones que aprendimos hace
unas semanas. Adicionalmente, en algunos casos, cuando queremos filtrar una variable
con que tenga varios valores podemos indicarlos con un vector. Por ejemplo, para 
obtener aquellos datos en los cuales el codigo_pais sea ARG, BOL o HTI podemos
indicarlo así:

```{r}
datos_salud |> 
  filter(codigo_pais %in% c("ARG", "BOL", "HTI"))
```

Práctica 2

a) Escriba el código para seleccionar las columnas "menor_igual_a_17" y "mayor_a_17".

```{r}
datos_salud |> 
  select(c(menor_igual_a_17,mayor_a_17))

```

b) Cuál es la clase de la columna menor_a_17? Cuál es la clase de la columna mayor_a_17?

```{r}
glimpse(datos_salud)

```

c) Escriba el código para filtrar datos_salud, para obtener aquellas filas en donde
el codigo_pais sea "ALB" y que el año sea del 2010 en adelante. Guarde los resultados
en un dataframe que se llame datos_albania_desde_2010.

```{r}
datos_albania_desde_2010 <- datos_salud |> 
  filter(codigo_pais == "ALB", anyo <= 2010)
  
```

d) Cuántas observaciones (filas) existen en datos_salud tales que el anyo esté entre
2005 y 2010 (incluidos). #Ojo en el enunciado!

```{r}
datos_entre2005y2010 <- datos_salud |> 
  filter(anyo >= 2005 & anyo <= 2010 )
  
```

e) Filtre para obtener solo aquellos datos cuyo anyo de registro es 2004 o 2012.

```{r}
datos_en_2004_o_2012 <- datos_salud |> 
  filter(anyo == 2004 | anyo == 2012)
```

```{r}
datos_salud |> filter(anyo %in% c(2004, 2012))
```


## Distinct

El distinct nos sirve para determinar cuántos valores distintos hay para una variable
o combinación de variables. 

Por ejemplo, si queremos eliminar los duplicados de un conjunto de datos, podemos
hacerlo con un distinct()

```{r}
datos_sin_duplicados <- datos_salud |> 
  distinct() #nos devuelve el dataset datos_salud sin filas duplicadas 
```

También podemos hacerlo para una sola columna, por ejemplo, si quisiéramos ver los
países diferentes que hay en datos_salud, podemos hacerlo así:

```{r}
datos_salud |> 
  distinct(codigo_pais)  

#para hacer la cuenta de una vez
datos_salud |> 
  distinct(codigo_pais) |> 
  count()
```

Con esto vemos que hay 100 países diferentes en datos_salud.

Podemos hacer distinct para diferentes columnas también:

```{r}
datos_salud |> 
  distinct(codigo_pais, anyo)
```

## Mutate

En ocasiones, es de mucha utilidad poder aplicar transformaciones a los datos que tenemos
en nuestro dataframe. Para transformar o crear columnas aplicándoles alguna función u operación, 
podemos usar la función mutate.

Por ejemplo, suponga que queremos sumar la totalidad de personas que fueron diagnosticadas
con la enfermedad para cada fila de nuestro conjunto de datos. Antes de poder lograr esto, 
debemos sin embargo transformar la columna "mayor_a_17" para que sea de tipo double, ya que
en el archivo original venía como tipo caracter, como comprobamos a continuación.

```{r}
glimpse(datos_salud)
```

Para convertirla en double, lo podemos hacer de la siguiente manera:
Aveces R se queja porque hay NA'S

```{r}
datos_salud_transformado <- datos_salud |> 
  mutate(mayor_a_17 = as.double(mayor_a_17))
```

Use un glimpse() para confirmar que la clase de la columna fue transformada correctamente:

```{r}
glimpse(datos_salud_transformado)
```

Podríamos querer crear una nueva columna que se llama "total_personas" que nos indique
la suma de las columnas menor_igual_a_17 y mayor_a_17. Eso lo podemos hacer así:

```{r}
datos_salud_con_total <- datos_salud_transformado |> 
  mutate(total_personas = menor_igual_a_17 + mayor_a_17)
```

Excelente! Hoy hemos aprendido cómo cargar datos en R, y el uso de las funciones
select, rename y mutate de dplyr.

Práctica

1. Al dataframe datos_salud_con_total añada una nueva columna llamada porcentaje_menor_17
que indique el porcentaje de personas con edad menor o igual a 17 que fueron diagnosticadas 
con la enfermedad para cada fila. Pista: Acá debe usar el mutate.

```{r}
datos_salud_con_total <- datos_salud_con_total |>
  mutate(porcentaje_menor_igual_17 =menor_igual_a_17/total_personas*100)

```

2. Cree una nueva columna llamada porcentaje_mayor_17 que indique el porcentaje de 
personas con edad mayor a 17 que fueron diagnosticadas con la enfermedad.

```{r}
datos_salud_con_total <- datos_salud_con_total |>
  mutate(porcentaje_mayor_a_17 =mayor_a_17/total_personas*100)
```

3. Cree una nueva columna que se llame porcentaje_total en donde sume porcentaje_menor_17
con porcentaje_mayor_17. 

```{r}
datos_salud_con_total <- datos_salud_con_total |>
  mutate(porcentaje_total = porcentaje_mayor_a_17 + porcentaje_menor_igual_17)
```

## Group_by y summarise

Existen 2 verbos muy útiles cuando queremos realizar cálculos para grupos de variables.
Suponga que estamos interesadas en saber cuántas personas en total de edad menor o igual a 17 
fueron diagnosticadas por cada país, independientemente del año. En R, podemos hacer
esto fácilmente con un group_by y luego un summarise.

```{r}
datos_por_pais <- datos_salud |> 
  group_by(codigo_pais) |> #agrupa los datos por pais
  summarise(total_menor_a_17 = sum(menor_igual_a_17)) #hace la suma de los valores por los grupos creados (en este caso país), hace calculo 
```

```{r}
View(datos_por_pais)
```

## Arrange (Así solito los ordena de mayor a menor.)

Podemos ordenar los datos de menor a mayor o de mayor a menor según con la función
arrange. Por ejemplo:

Use el dataset datos_por_pais para responder cuál es el país que tuvo menos personas 
menores de 17 años diagnosticadas.

```{r}
datos_por_pais |> 
  arrange(total_menor_a_17) #ordenar los datos de menor a mayor según la columna indicada
```

y el que tuvo más?

```{r}
datos_por_pais |> 
  arrange(desc(total_menor_a_17)) #ordena los datos de mayor a menor según la columna indicada
```

Práctica

1. Use el dataset datos_salud para determinar cuántas personas en total fueron diagnosticadas 
por año.

```{r}
datos_por_ano <- datos_salud_con_total |> 
  group_by(anyo) |> #agrupa los datos por anyo
  summarise(personas_diagnosticadas_ano = sum(total_personas)) #hace la suma de los valores por los grupos creados (en este caso país), hace calculo 
  
```

2. Cuál es el año que tuvo más diagnosticados.

```{r}
  datos_por_ano |>
   arrange(personas_diagnosticadas_ano)
```

3. Cuál es el año que tuvo menos diagnosticados.

```{r}
datos_por_ano |>
   arrange(desc(personas_diagnosticadas_ano))
```

4. Cuántas personas diagnosticadas hubo en total por país, desde el año 2010 en adelante?

```{r}

datos_salud_2010_1 <- datos_salud_con_total |>
  filter(anyo >= 2010) |>
  group_by(codigo_pais) |>
  summarise(personas_diagnosticadas_2010_1 = sum(total_personas))

```

# Clase #8

---
title: "Sesión 8 Más sobre doma (manejo) de datos"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-03-19"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(dplyr)
library(readr)
library(readxl)
library(tidyr)# doma de datos
library(janitor) #limpieza de datos
```

# Limpieza de nombres con janitor

En sesiones anteriores aprendimos que al seleccionar variables para un conjunto de
datos, hay que tener cuidado cuando los nombres tienen espacios o caracteres especiales.
Por ejemplo, suponga que estamos trabajando con el conjunto de datos salud.

```{r}
datos_salud <- read_excel("datos/salud.xlsx") # Lee los datos de excel y los carga a R
```

Los nombres de las columnas son

```{r}
colnames(datos_salud)
```

Por lo tanto si queremos seleccionar solo la columna Codigo iso3 debemos hacerlo 
colocando el nombre de la columna entre comillas:

```{r}
datos_salud |> 
  select(`Codigo iso3`)
```
#Clean names - nos reinicia todos los datos y además que los cambia automaticamente al formato de datos de R.
Si tenemos que realizar muchas manipulaciones de datos, esto a veces puede resultar
tedioso. Una opción podría ser cambiar los nombres de las columnas manualmente con 
rename, otra puede ser utilizar la función clean_names de janitor de la siguiente
manera: Para darme cuenta cómo quedó, lo que hago es llamar colnames, y ahí me lanza 

```{r}
datos_salud <- datos_salud |> 
  clean_names()
```

Ahora, los nombres de las columnas son automáticamente "limpiados" con las recomendaciones
para el lenguaje R:
a<A
```{r}
colnames(datos_salud)
```

La función clean_names limpia los nombres de las columnas, colocándolos en minúscula,
y además utilizando _ para concatenar palabras si la columna tiene más de una.

Ahora, si queremos seleccionar la columna codigo_iso3 podemos hacerlo así:
```{r}
datos_salud |> 
  select(codigo_iso3)
```

# Joins con dplyr - Cruces con otras tablas

En ocasiones, necesitamos hacer uniones entre tablas para poder enriquecer la 
información que queremos analizar. Para enriquecer datos con información de 
otras tablas, contamos con los joins de la librería dplyr.

Por ejemplo, suponga que a los datos_salud, usted les quiere añadir una nueva
columna que indique el nombre de los países. Usted cuenta con otro conjunto de datos
llamado informacion_paises en formato csv que contiene los nombres de los países de 
acuerdo a sus codigos iso entre otra información.

Ejercicio.

Cargue los datos de informacion_paises.csv:

```{r}
informacion_paises <- read_csv("datos/informacion_paises.csv")
```

Visualice los datos que acaba de cargar:

```{r}
View(informacion_paises)
```

Para añadir el nombre del país a datos salud vamos a utilizar un left_join.
Un left_join es una función que nos permite unir 2 conjuntos de datos por medio 
de una llave común, conservando todos los datos del conjunto de datos de la izquierda.
El by: significa la igualdad, como el buscarv en excel.
En este caso, al examinar informacion_paises, vemos que la columna que tiene el codigo 
iso3 se llama iso3, entonces el cruce se hace así:
Antes de hacer el join, hay que preguntarse cuales son los datos que yo necesito. 
Dentro del left join (lo que quiero enriquecer, con qué lo quiero enriquecer)
Y el by es el que tienen en común ambos

```{r}
datos_salud_con_pais <- left_join(datos_salud, informacion_paises,
                                   by = c("codigo_iso3" = "iso3"))
```

Observe el conjunto de datos creado:

```{r}
View(datos_salud_con_pais)
```

Acá es importante ver que debe tener cuidado al hacer los joins, pues el resultado
contendrá todas las columnas de ambas tablas. Una buen técnica es primero elegir las columnas 
que queremos conservar y luego hacer el join.

Por ejemplo:

```{r}
informacion_paises_iso3 <- informacion_paises |> 
  select(nombre, iso3)
```

Ahora sí, hacemos el join:

```{r}
nuevos_datos_salud_con_pais <- left_join(datos_salud, informacion_paises_iso3,
                                   by = c("codigo_iso3" = "iso3"))
```

Si queremos reacomodar el orden de las columnas, podemos usar otra función de dplyr
llamada relocate:
Esto ayuda para darle el formato que yo neecesito, después de haber hecho el join 

```{r}
datos_salud_con_pais_ordenado <- nuevos_datos_salud_con_pais |> 
  relocate(nombre, 
           codigo_iso3, 
           anio, 
           edad_0_17, 
           edad_18_adelante)
```

Práctica

1. Elimine la columna codigo_iso3 del dataset datos_salud_con_paises_ordenado.

```{r}
datos_salud_sin_codigo <- datos_salud_con_pais_ordenado |>
  select(-codigo_iso3)
```

2. Suponga que ahora usted quiere añadir la columna llamada name y phone_code de cada
país al dataset que obtuvo en el punto anterior. Escriba el código correspondiente para lograr
esto:

```{r}
informacion_de_paises <- informacion_paises |>
  select(nombre, name, phone_code) 
datos_salud_enriquecido <- left_join(datos_salud_sin_codigo,informacion_de_paises)
                           by= c("nombre" = "nombre")

```

3. Ordene los datos de acuerdo a la columna año en orden ascendente.

```{r}
datos_salud |>
  arrange(anyo)
```

4. Obtenga el promedio de personas con edad menor o igual a 17 que fueron diagnosticadas
por año.

```{r}
menor_17_por_anio <- datos_salud_enriquecido |> 
  group_by(anio) |> 
  summarise(promedio_menores_17 = mean(edad_0_17))
```

# Manejo de NAs con tidyr

Utilzaremos este sencillo conjunto de datos de ejemplo: Tibble es como crear un data frame. 

```{r}
datos_ficticios <- tibble(id = c(254, 254, 254, 369, 369, 369, 147, 147, 147),
                          sitio = c("NORTE", "SUR", "ESTE", "NORTE", "SUR",
                                    "ESTE", "NORTE", NA, "ESTE"),
                          valor = c(2500, NA, 1000, NA, 3700, 800, 4200, 2500, NA)
)

```

Para filtrar los registros que son NA para alguna columna, podemos hacerlo de la 
siguiente manera.

```{r}
datos_na <- datos_ficticios |>
  filter(is.na(valor)) # Filtra en donde valor sea na
```

La expresión anterior filtra los registros donde la columna valor es NA.

Si queremos dejar solamente aquellas filas en donde no haya ningún NA, podemos
usar la función drop_na()

```{r}
datos_sin_na <- datos_ficticios %>%
  drop_na()
```

Si quisiéramos reemplace todos los NA con algún valor, podemos hacerlo usando la 
función replace_na() de tidyr. Por ejemplo:

```{r}
datos_ficticios_sin_na <- datos_ficticios %>% 
  mutate(valor = replace_na(valor, 0))
```

Práctica para la casa 

1. Filtre datos_ficticios para obtener solo aquellas filas en donde la columna
sitio sea NA.

```{r}
datos_na <- datos_ficticios |>
  filter(is.na(valor))
   
```

2. Filtre datos_ficticios para obtener solo aquellas filas en donde la columna
sitio no sea NA.

```{r}

```

3. Escriba el código para que en los campos en donde sitio sea NA, aparezca la 
palabra "Sin información".

```{r}

```

# Clase #9

---
title: "Creación de gráficos en R"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-03-26"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(ggplot2)
library(datos)
library(dplyr)
library(datos)
```

# ggplot2

En esta clase aprenderemos cómo visualizar nuestros datos usando el paquete ggplot2. 
De los muchos sistemas que posee R para hacer gráficos, ggplot2 es uno de los más 
elegantes y versátiles. 

Para empezar a construir un gráfico con ggplot, necesitamos especificar algunas
propiedades básicas. La plantilla básica para construir un gráfico es la siguiente:

```
ggplot(data = <DATOS>) +
  <GEOM_FUNCION>(mapping = aes(<MAPEOS>))
```

Acá, en <DATOS> debemos especificar los datos que queremos utilizar para crear
el gráfico, <GEOM_FUNCION> nos permite indicar qué tipo de gráfico queremos crear.
Algunos ejemplos de GEOM_FUNCION son:

geom_point (para hacer gráficos de scatter)
geom_smooth (para hacer gráficos de líneas suavizadas)
geom_bar (para hacer gráficos de barras)

La variable mapping, define cómo se “mapean” o se asignan las variables del conjunto 
de datos a propiedades visuales. El argumento de mapping siempre aparece emparejado 
con aes() y los argumentos x e y dentro de aes() especifican qué variables asignar a 
estos ejes.

## Gráfico de dispersión

Los gráficos de dispersión, también conocidos como gráficos de puntos son de utilidad
cuando queremos visualizar la relación entre 2 variables continuas.

Para crear un gráfico de dispersión utilizamos la geometría geom_point. Veamos esto 
con un ejemplo. 

Primero cargaremos los datos millas de la librería datos y lo guardaremos en un 
objeto que se llame datos_millas: es decirle a R, vaya busque en datos millas

```{r}
datos_millas <- datos::millas
```

El data frame millas contiene observaciones para 38 modelos de automóviles.

```{r}
glimpse(datos_millas)
```

Entre las variables del data frame millas se encuentran:

- cilindrada: tamaño del motor del automóvil, en litros.

- autopista: medida de la eficiencia del uso de combustible de un automóvil en 
carretera, en millas por galón. (Mientras mayor es la variable autopista, la eficiencia 
es mayor)

Para ver en mayor detalles las variables de millas podemos buscar su ayuda:
```{r}
?millas
```

Suponga que estamos interesadas en saber si hay alguna relación entre la cilindrada
y la eficiencia (autopista) del motor. Una manera útil de ver esto es si realizamos
un gráfico. Para ver cómo la cilindrada se relaciona con la autopista (eficiencia)  
podemos hacer esto:

```{r}
ggplot(data = datos_millas) + #indica el conjunto de datos
  geom_point(mapping = aes(x = cilindrada, y = autopista)) #indica el mapeo que queremos hacer
```

Pregunta: A partir del gráfico anterior, cree que haya una relación entre la 
cilindrada y la autopista (eficiencia)?

a) Sí, al parecer la tendencia indica que a mayor cilindrada del motor, hay mayor autopista (eficiencia).
b) No, parece que no hay ninguna relación entre la cilindrada y la eficiencia.
c) Sí, al parecer la tendencia indica que a mayor cilindrada, la autopista (eficiencia) disminuye. Esta**

Observe que por defecto, el color de los puntos es negro. Podemos especificar
si queremos cambiar el color, añadiendo el argumento color afuera de mapping.
Esto es:

```{r}
ggplot(data = datos_millas) + #indica el conjunto de datos
  geom_point(mapping = aes(x = cilindrada, y = autopista), color = "blue")
```

Podemos inclusive especificar si queremos usar otra figura en vez de puntos, así:

```{r}
ggplot(data = datos_millas) + #indica el conjunto de datos
  geom_point(mapping = aes(x = cilindrada, y = autopista), shape = "triangle")
```

También podemos especificar el tamaño:

```{r}
ggplot(data = datos_millas) + #indica el conjunto de datos
  geom_point(mapping = aes(x = cilindrada, y = autopista), shape = "triangle", size = 4)
```

La lista de figuras disponibles puede encontrarlas [acá](https://ggplot2.tidyverse.org/articles/ggplot2-specs.html) 

Importante:
Cuando vamos a realizar un gráfico, debemos tener claro qué es lo que queremos
visualizar. Si queremos ver cuál es la relación entre 2 variables, la variable que
va en el eje x se llama variable independiente, y la que va en el eje y sería la
variable dependiente. Cuando graficamos y vs x, generalmente queremos entender cómo
x afecta a y.

Ahora, supongamos que nos interesa saber cómo la variable clase del vehículo se 
relaciona con la cilindrada y la autopista. El argumento mapping nos permite
añadir una nueva "capa" que represente otra variable. Por ejemplo, si queremos
añadir las clases con diferentes colores, lo hacemos así:

```{r}
ggplot(data = datos_millas) + 
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase))
```

Observe que este argumento color, va adentro de mapping, y le especificamos una variable
que queramos representar en el gráfico, no un color específico.

Tenemos otras opciones, que podremos usar dependiendo de lo que queramos graficar.
Por ejemplo tal vez queremos indicar la clase con distintas figuras (shape):

```{r}
ggplot(data = datos_millas) + 
  geom_point(mapping = aes(x = cilindrada, y = autopista, shape = clase))
```

OJO: ggplot por defecto solo nos permite usar shape para un máximos de 6 variables
categóricas. Para este caso particular, no nos convendría entonces usar shape.

Si queremos indicar la clase con distintos tamaños, usamos el argumento size:

```{r}
ggplot(data = datos_millas) + 
  geom_point(mapping = aes(x = cilindrada, y = autopista, size = clase))
```

OJO: En este caso recibimos una advertencia porque usar size en una variable
discreta no es muy recomendado.

Si queremos indicar la clase con distintos niveles de transparencia, sería:

```{r}
ggplot(data = datos_millas) + 
  geom_point(mapping = aes(x = cilindrada, y = autopista, alpha = clase))
```

OJO: En este caso recibimos una advertencia porque usar alpha en una variable
discreta no es muy recomendado.

Práctica.

1. Realice un gráfico de dispersión que le ayude a ver si existe alguna relación
entre los cilindros de un auto y su autopista (eficiencia)

```{r}
ggplot(data = datos_millas) + #indica el conjunto de datos
  geom_point(mapping = aes(x = cilindros, y = autopista)) #indica el mapeo que queremos hacer
```

2. Qué intepreta del gráfico anterior?


3. Añada el código para que la figura que representa los puntos no sea un círculo. 
Experimente con algunas de las que encuentre [acá](https://ggplot2.tidyverse.org/articles/ggplot2-specs.html).

```{r}
ggplot(data = datos_millas) +
  geom_point(mapping = aes(x = cilindros, y = autopista), shape = "square")
  
```


3. Añada la variable combustible al gráfico que hizo en el punto 1 para que el tipo
de combustible se muestre con distintos colores.

```{r}
ggplot(data = datos_millas) +
  geom_point(mapping = aes(x = cilindros, y = autopista,color = combustible))
```

4. Repita el paso anterior pero en vez de añadir combustible con distintos colores 
añádalo para que se represente por medio de distintas figuras.

```{r}
ggplot(data = datos_millas) +
  geom_point(mapping = aes(x = cilindros, y = autopista,shape = combustible))
```

5. Parece haber alguna relación entre el combustible y la autopista?


6. Parece haber alguna relación entre los cilindros y el combustible?



## Gráfico de líneas suavizado

Cuando queremos visualizar la relación entre variables por medio de una línea suavizada
para visualizar tendencias podemos usar la geometría geom_smooth.

Recordemos el caso que vimos anteriormente donde queremos ver la relación entre las
variables cilindrada y autopista por medio de un gráfico de dispersión:

```{r}
ggplot(data = datos_millas) + #indica el conjunto de datos
  geom_point(mapping = aes(x = cilindrada, y = autopista)) #indica el mapeo que queremos hacer
```

Si queremos ahora ver la tendencia con línea suavizada usamos geom_smooth en vez 
de geom_point.

```{r}
ggplot(data = datos_millas) + 
  geom_smooth(mapping = aes(x = cilindrada, y = autopista))
```

Qué pasa si tal vez quiero añadir una tercera variable al gráfico como parte de
la visualización? Recordemos que para geom_point, usábamos color, size, shape o alpha.
Para geom_smooth, podemos especificar por ejemplo linetype (tipo de línea), group o color. 
Por ejemplo, para representar la variable traccion con diferentes tipos de líneas:

```{r}
ggplot(data = datos_millas) + 
  geom_smooth(mapping = aes(x = cilindrada, y = autopista, linetype = traccion))
```

Si no recordamos qué es la variable traccion:
```{r}
?millas
```

Otra opción, representando traccion con líneas de distintos colores:

```{r}
ggplot(data = datos_millas) + 
  geom_smooth(mapping = aes(x = cilindrada, y = autopista, color = traccion))
```

## Usar 2 geometrías en el mismo gráfico

Una de las cosas divertidas y útiles de utilizar ggplot para nuestros gráficos es
que podemos crear gráficos con varias geometrías. Por ejemplo, suponga que al gráfico
que creamos arriba queremos añadirle además los puntos que representan las observaciones.
Podemos hacerlo así:

```{r}
ggplot(data = datos_millas) +
  geom_smooth(mapping = aes(x = cilindrada, y = autopista, color = traccion)) +
  geom_point(mapping = aes(x = cilindrada, y = autopista),color = "yellow")
```

Observe que todos los puntos aparecen en color negro. Si queremos diferenciarlos
por color dependiendo de la traccion podemo hacerlo así:

```{r}
ggplot(data = datos_millas) +
  geom_smooth(mapping = aes(x = cilindrada, y = autopista, color = traccion)) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = traccion))
```

Observe que el código de arriba tiene cierta repetición en las líneas 238 y 239.
Esto se puede solventar indicando el mapping dentro de la función ggplot en vez de
geom_point y geom_smooth:

```{r}
ggplot(data = datos_millas, mapping = aes(x = cilindrada, y = autopista, color = traccion)) +
  geom_smooth() +
  geom_point()
```

Práctica.

Recree los gráficos que se le muestran.

Gráfico 1
```{r}

```

Gráfico 2
```{r}

```

## Gráficos de barras

Otro tipo de gráfico muy útil es el gráfico de barras. Para este tipo de gráfico
una de las geometrías que se usa es geom_bar.

Para este ejemplo vamos a utilizar otra dataset llamados diamantes.

```{r}
datos_diamantes <- datos::diamantes
```

Observe los datos_diamantes

```{r}
glimpse(datos_diamantes)
```

Preguntas:

a. Cuántas observaciones (filas) tiene datos_diamantes?

```{r}

```

b. Qué significan los nombres de las variables (columnas) de datos_diamantes?

```{r}

```

c. Cuántos cortes distintos tiene datos_diamantes?

```{r}

```

d. Cuántas observaciones hay para cada corte? 

```{r}

```

Suponga que queremos visualizar cuántas observaciones tiene cada corte. Para ello,
otra cosa que podemos es generar un gráfico de barras que automáticamente haga la 
cuenta por nosotros. Esto lo podríamos hacer así:

```{r}
ggplot(data = datos_diamantes) +
  geom_bar(mapping = aes(x = corte)) 
```

Si quisiéramos que las barras queden acostadas, podemos pasar la variables al eje y,
de la siguiente manera:

```{r}
ggplot(data = datos_diamantes) +
  geom_bar(mapping = aes(y = corte)) 
```

Suponga que queremos añadir adicionalmente la variable claridad al gráfico. Una
forma de hacerlo es añadiendo el argumento fill con la variable adicional que deseamos
visualizar:

```{r}
ggplot(data = datos_diamantes) +
  geom_bar(mapping = aes(x = corte, fill = claridad)) # fill indica que va a llenar las barras con la variable indicada  
```


Muy bien! Hemos aprendido a crear los tipos más utilizados de gráficos con ggplot2. 
Pronto aprenderemos cómo crear otros tipos de gráficos y a personalizarlos más a nuestro
antojo.

# Clase #11

---
title: "Más sobre gráficos y su personalización en R"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-04-08"
output:
  pdf_document: default
  html_document: default
editor_options:
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(ggplot2)
library(datos)
library(dplyr)
```

## Más sobre gráficos de barras

En las clases anteriores aprendimos cómo crear gráficos de barras. Vimos que 
estos gráficos nos permiten mostrar las cantidades para distintas categorías de 
una variable discreta. Hay un par más de ajustes que podemos hacer si queremos 
mostrar la información de manera diferente en este tipo de gráfico.

Recordemos el caso de los datos sobre diamantes:

```{r}
datos_diamantes <- datos::diamantes
```

El caso más sencillo es el siguiente:

```{r}
grafico_barras_sencillo <- ggplot(data = datos_diamantes) +
  geom_bar(mapping = aes(x = corte, fill = claridad)) 

grafico_barras_sencillo
```

Es un poco difícil comparar las cantidades relativas de claridad de esta manera.
Una manera diferente de mostrar estos datos es añadir un argumento llamado
position, que nos pemitirá apilar los datos de manera distinta.

Si usamos el argumento position = fill, hace que cada conjunto de barras apiladas 
tenga la misma altura. Esto permite más facilidad para comparar proporciones entre 
grupos. El aestetic es para ver cuáles variables vamos a usar. 

```{r}
grafico_barras_fill <- ggplot(data = diamantes) +
  geom_bar(mapping = aes(x = corte, fill = claridad), position = "fill")

grafico_barras_fill
```

Si usamos position = "dodge", este coloca los objetos superpuestos uno al lado del otro. Esto hace que sea más fácil comparar valores individuales.

```{r}
grafico_barras_dodge <- ggplot(data = diamantes) +
  geom_bar(mapping = aes(x = corte, fill = claridad), position = "dodge")

grafico_barras_dodge
```

## Histogramas

Cuando hacemos gráficos de barras, en el eje x usamos una variable discreta (es
decir, que tiene un número limitado de valores).

Por otro lado, una variable es continua si puede adoptar un set infinito de valores 
ordenados. Los números y fechas-horas son dos ejemplos de variables continuas. Para 
examinar la distribución de una variable continua, puedes usar un histograma, cuya
geometría es geom_histogram().

Por ejemplo, si queremos hacer un gráfico que muestre en el eje x los quilates
en vez del corte, podemos hacer esto:

```{r}
ggplot(data = datos_diamantes) +
  geom_histogram(mapping = aes(x = quilate), binwidth = 0.5)
```

Un histograma segmenta el eje horizontal en rangos equidistantes y después hace uso 
de la altura de la barra para mostrar el número de observaciones que corresponden a 
cada unidad o barra. En el gráfico anterior, la barra más alta muestra que al menos 
30,000 observaciones tienen un valor de quilate entre 0.25 y 0.75, que son los bordes 
izquierdo y derecho de la barra.

Si quieres una tabla que muestre los números exactos de cada barra para cierto 
binwidth, puedes hacer uso de las funciones count de dplyr y cut_width de ggplot2
como se muestra a continuación:

```{r}
datos_diamantes |> 
  count(cut_width(quilate, 0.5))
```

Puedes definir el ancho de los intervalos de un histograma con el argumento binwidth, que es medido en las unidades de la variable x. Siempre deberías explorar una variedad de distintas medidas para el ancho del intervalo cuando estés trabajando con histogramas, pues distintas medidas pueden revelar diferentes patrones. Por ejemplo, así es como luce la gráfica anterior cuando escogemos un binwidth más pequeño.

```{r}
ggplot(data = datos_diamantes) +
  geom_histogram(mapping = aes(x = quilate), binwidth = 0.1)
```

Ejercicio

1. Genere la tabla que muestre la cantidad de diamantes en cada intervalo del gráfico anterior.

```{r}
datos_diamantes |> 
  count(cut_width(quilate,0,1))

```

2. Cómo haría para que el color del histograma sea diferente, por ejemplo azul?

```{r}
ggplot(data = datos_diamantes) +
 geom_histogram(mapping = aes(x = quilate), binwidth = 0.1, fill = "blue")
```

## Añadir etiquetas

El punto de inicio más sencillo para convertir un gráfico exploratorio en un gráfico 
expositivo es usando buenas etiquetas. Agregamos etiquetas con la función labs(). 
Usaremos los datos de millas:

```{r}
datos_millas <- datos::millas
```

Recordemos que podemos crear un gráfico con 2 geometrías como se muestra a continuación:

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  geom_smooth(mapping = aes(x = cilindrada, y = autopista), se = FALSE) #se = FALSE eliminar la "sombra"
```

Si queremos añadir un título a este gráfico, lo hacemos con labs y el argumento title:

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  geom_smooth(mapping = aes(x = cilindrada, y = autopista), se = FALSE) +
  labs(
    title = "Eficiencia del combustible vs la cilindrada del motor según clase de auto"
    )
```

Si necesitas agregar más texto, hay otras dos etiquetas útiles que puedes usar en 
ggplot2 versión 2.2.0 y superiores:

- El subtítulo, del inglés subtitle, agrega detalles adicionales en una fuente más pequeña debajo del título.

- La leyenda, del inglés caption, agrega texto en la parte inferior derecha del gráfico, suele usarse para describir la fuente de los datos.

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  geom_smooth(mapping = aes(x = cilindrada, y = autopista), se = FALSE) +
  labs(
    title = "Eficiencia del combustible vs la cilindrada del motor según clase de auto",
    subtitle = "Datos recolectados entre 1999 y 2008",
    caption = "Fuente: fueleconomy.gov"
  )
```

También puedes usar labs() para reemplazar los títulos de ejes y leyendas. Por lo 
general, es una buena idea reemplazar los nombres cortos de las variables con 
descripciones más detalladas e incluir las unidades.

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  geom_smooth(mapping = aes(x = cilindrada, y = autopista), se = FALSE) +
  labs(
    title = "Eficiencia del combustible vs la cilindrada del motor según tipo de automóvil",
    subtitle = "Datos recolectados entre 1999 y 2008",
    caption = "Fuente: fueleconomy.gov",
    x = "Tamaño del motor (litros)", # Ajusta nombre del eje x
    y = "Eficiencia de combustible en carretera (millas)", # Ajusta nombre del eje y
    color = "Tipo de automóvil" # Ajusta nombre de variable con color
  )
```

## Ajustar la posición de la leyenda

Para controlar la posición general de la leyenda, podemos hacerlo por medio de la 
configuración con theme() del inglés tema. Por ejemplo:

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  theme(legend.position = "bottom")
```

Para colocar la leyenda en arriba, puede usar legend.position = "top". Para colocar
la leyenda debajo, puede usar legend.position = "bottom". La posición por defecto 
de la leyenda es legend.position = "right".

Práctica 1

Vamos a cargar un conjunto de datos para todos los vuelos que despegaron de Nueva York (con origen JFK, LGA o EWR) durante el año 2013.

```{r}
vuelos <- datos::vuelos
```

1. Veamos la ayuda de vuelos:

```{r}
?vuelos
vuelos <- vuelos |> 
  mutate(mes_nombre = case_when(
    mes == 1 ~ "enero"
    mes == 2 ~ "febrero"
    mes == 3 ~ "marzo"
    mes == 4 ~ "abril"
    mes == 5 ~ "mayo"
    mes == 6 ~ "junio"
    mes == 7 ~ "julio"
    mes == 8 ~ "agosto"
    mes == 9 ~ "setiembre"
    mes == 10 ~ "octubre"
    mes == 11 ~ "noviembre"
    mes == 12 ~ "diciembre"
    TRUE ~ NA_character_
    )) |> 
  select()
```

2. Cuántos vuelos despegaron de Nueva York durante el 2013?
336


3. Haga un gráfico de barras que muestre la cantidad de vuelos por mes en este
conjunto de datos.

```{r}
ggplot(data = vuelos) +
  geom_bar(mapping = aes(x = mes)) +
      scale_x_discrete(limits = seq(1:12))       
             
```
# scale_x_discrete(limits = seq(1:12)

4. De su gráfico interprete: cuál mes tuvo más vuelos, cuál mes tuvo menos vuelos?


5. Al gráfico que creó en el punto 3 añada la variable origen por medio del argumento fill. 

```{r}
ggplot(data = vuelos) +
  geom_bar(mapping = aes(x = mes, fill = origen)) +
  scale_x_discrete(limits = c("ene", "feb", "mar", "abr", "may", "jun", "jul", "ago", "set", "oct", "nov", "dic"))
```
#respuesta EWR

6. Cuál aeropuerto de origen tuvo más vuelos en el año 2013? Trate de obtener
esta información mediante un gráfico.

```{r}
ggplot(data = vuelos) +
  geom_bar(mapping = aes(x = mes, fill = origen), position = "dodge") +
  scale_x_discrete(limits = c("ene", "feb", "mar", "abr", "may", "jun", "jul", "ago", "set", "oct", "nov", "dic"))

```

7. Personalice el gráfico colocando: título, subtítulo, caption. Además ajuste la 
posición de la leyenda como mejor le parezca.

```{r}

```

## Temas

Finalmente, puedes personalizar los elementos de tu gráfico que no son datos aplicando 
un tema. ggplot2 nos provee 8 tipos de temas diferentes: 

- theme_gray() :Fondo gris, es el tema por defecto
- theme_bw() : Fondo blanco con rejillas
- theme_classic() : Fondo blanco y ejes, sin rejillas
- theme_void() : Fondo vacío, solo se ven las geometrías
- theme_dark() : Fondo oscuro para contraste
- theme_light() : Ejes claros y rejillas
- theme_linedraw() : Solo líneas negras
- theme_minimal() : tema mínimo, sin fondo

Por ejemplo, añadamos el theme_void() al gráfico de autopista vs cilindrada:

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  theme(legend.position = "bottom") +
  theme_void()
```

Práctica

Experimente con los distintos temas para ver cómo cambia el gráfico

```{r}

```

## Añadir una paleta de colores a nuestro gráfico

Hemos aprendido mucho sobre cómo personalizar nuestros gráficos, desde colocar
títulos, nombres de los ejes, posiciones de las leyendas, entre otros.
Un último truco que vamos a aprender es darle una paleta de colores específica 
a nuestro gráfico. 

Lo primero que debemos hacer, es crear un vector que contenga los códigos con 
los colores que queremos en nuestra paleta de colores.

```{r}
mi_paleta <- c("#0070FF","#58508D","#BC5080","#FF6361",
               "#FFA600", "#090C9B", "#FF9966", "#002147")
                        
```
                        
Para aplicar la paleta a un gráfico de ggplot, añadimos:

- scale_fill_manual() para boxplots, gráficos de barra, de violín entre otros.
- scale_color_manual() para gráficos de líneas, smooth y puntos.

Por ejemplo, supongamos que queremos que ggplot use estos colores en vez de los 
colores "por defecto" que tiene para un gráfico de puntos. Tomemos el gráfico
de millas para ilustrar el ejemplo:

```{r}
ggplot(datos_millas) +
  geom_point(mapping = aes(x = cilindrada, y = autopista, color = clase)) +
  scale_color_manual(values = mi_paleta) # ajusta la paleta deseada
```

Si queremos usar la paleta por ejemplo para un gráfico de barras, podemos hacerlo
así:

```{r}
ggplot(data = datos_diamantes) +
  geom_bar(mapping = aes(x = corte, fill = claridad)) +
  scale_fill_manual(values = mi_paleta) #ajusta la paleta
```

Una página que puede utilizar para observar colores y obtener su código es [esta](https://coolors.co/colors)

Práctica 2.

1. Use los datos de datos_diamantes para graficar las variables que desee (el gráfico
puede ser de cualquiera de los tipos que hemos estudiado). Además, cree una paleta 
de colores a su gusto y úsela para personalizar su gráfico.

```{r}
ggplot(data = datos_diamantes) +
  geom_bar(mapping = aes(x = corte, fill = claridad)) +
  scale_fill_manual(values = mi_paleta) #ajusta la paleta
```

## Guardar un gráfico

Podemos guardar nuestro gráficos en png o pdf usando la función ggsave. Los formatos
permitidos son pdf y png.

Por defecto, ggsave guarda el último gráfico que creamos:
```{r}
ggsave("un_grafico.pdf")
```

Si queremos guardar un gráfico específico, podemos pasar un argumento plot con el 
nombre del gráfico que queremos guardar.

```{r}
ggsave("un_grafico2.pdf", plot = grafico_barras_sencillo) #ajustar nombre_de_grafico
```

# Clase #12

---
title: "Introducción al análisis exploratorio de datos"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-04-18"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(dplyr)
library(ggplot2)
library(datos)
```

# Análisis exploratorio de datos (EDA)

## Términos importantes

Una **variable** es una cantidad, cualidad o característica mesurable, es decir, 
que se puede medir. Puede ser cuantitativa o no cuantitativa.

Un **valor** es el estado de la variable en el momento en que fue medida. El valor 
de una variable puede cambiar de una medición a otra.

Una **observación** es un conjunto de mediciones realizadas en condiciones similares 
(usualmente todas las mediciones de una observación son realizadas al mismo tiempo y 
sobre el mismo objeto). Una observación contiene muchos valores, cada uno asociado 
a una variable diferente. En algunas ocasiones nos referiremos a una observación 
como un punto específico (data point en inglés).

Los **datos tabulares** son un conjunto de valores, cada uno asociado a una variable 
y a una observación. Los datos tabulares están ordenados si cada valor está almacenado 
en su propia “celda”, cada variable cuenta con su propia columna, y cada observación 
corresponde a una fila.

Vamos a cargar los datos de diamantes

```{r}
diamantes <- datos::diamantes
```

Un par de funciones que funcionan muy bien para iniciar a explorar nuestros datos
son glimpse de dplyr, y summary de R base.

```{r}
glimpse(diamantes)
```

```{r}
summary(diamantes)
```

Algunas de las primeras preguntas que podemos responder son:

a. Cuántas variables hay en estos datos? 

10 variables 

b. Qué es un valor en estos datos? Cada una de las menciones
Cuántos valores hay? Hay 53940



c. Qué es una observación en estos datos? Cuántas observaciones hay?

Hay 53940


d. Son estos datos tabulares?

Sí.



Observamos que al hacer un análisis exploratorio de datos, una de las primeros pasos
que tenemos que hacer es entender la población de datos que tenemos, su tipo, cantidad
de variables y estadísticas generales.

## Variación

La variación es la tendencia de los valores de una variable a cambiar de una medición 
a otra. Es fácil observar dicha variación en la vida real; si mides cualquier variable 
continua dos veces obtendrás diferentes resultados. La variación de cada variable 
sigue un patrón específico y este puede revelar información interesante. La mejor 
manera de entender dicho patrón es visualizando la distribución de los valores de la 
variable.

### Visualizando distribuciones

Cómo visualizar la distribución de una variable dependerá de si la variable es 
categórica o continua. Una variable es categórica si únicamente puede adoptar un 
valor correspondiente a un grupo limitado de valores. En R las variables categóricas 
usualmente son guardadas como vectores de factores o de caracteres. Para examinar 
la distribución de una variable categórica, usa un gráfico de barras:

```{r}
ggplot(data = diamantes) +
  geom_bar(mapping = aes(x = corte))
```

Como ya sabemos, la altura de las barras muestra cuántas observaciones corresponden 
a cada valor de x. Recordemos que podemos calcular las alturas de las barras con 
dplyr::count() de la variable que estamos graficando.

```{r}
diamantes %>% 
  count(corte)
```

Una variable es continua si puede adoptar un set infinito de valores ordenados. 
Los números y fechas-horas son dos ejemplos de variables continuas. Para examinar 
la distribución de una variable continua, podemos usar un histograma en lugar de
un gráfico de barras:

```{r}
ggplot(data = diamantes) +
  geom_histogram(mapping = aes(x = quilate), binwidth = 0.5)
```

Recuerdemos que podemos calcular esto también manualmente combinando dplyr::count() 
y ggplot2::cut_width():

```{r}
diamantes %>% 
  count(cut_width(quilate, 0.5))
```
 
### Otra distribución continua

Supongamos que deseamos añadir otra variable en el mismo gráfico. Como ya hemos
aprendido, podemos hacerlo añadiendo la variable dentro del aes de ggplot. Por 
ejemplo así:

```{r}
ggplot(data = diamantes) +
  geom_histogram(mapping = aes(x = quilate, fill = corte), binwidth = 0.5)
```

No obstante, puede ser un poco difícil observar comportamientos porque los histogramas
pueden sobreponerse.

Si deseamos sobreponer múltiples histogramas en la misma gráfica, lo más recomendable
es usar la geometría geom_freqpoly() (polígonos de frecuencia) en lugar de geom_histogram(). 

geom_freqpoly() realiza el mismo cálculo que geom_histogram(), pero usa líneas en 
lugar de barras para mostrar los totales. Es mucho más fácil entender líneas que 
barras que se sobreponen.

```{r}
ggplot(data = diamantes, mapping = aes(x = quilate, colour = corte)) +
  geom_freqpoly(binwidth = 0.1)
```

La clave para hacer buenas preguntas será confiar en tu curiosidad (¿sobre qué 
quieres aprender más?), así como en tu escepticismo (¿de qué manera podría ser esto 
engañoso?).

Una buena práctica a veces es limitar o filtrar los datos para concentrar la
búsqueda de patrones en ciertos rangos. Por ejemplo, en los datos de diamantes
que estamos estudiando, hay pocos datos mayores a 3, y muchos datos menores a 3.
Una idea que podríamos explorar es hacer el histograma para diamantes pequeños
para observar mejor su comportamiento.

Práctica 1.

a. Filtre los datos para obtener solamente los diamantes cuyo valor de quilate
es menor a 3. Almacénelos en un objeto que se llame pequenos.

```{r}
pequenos <- diamantes |> 
  filter(quilate < 3)
```

b. Haga un histograma solamente para los diamantes pequenos. Pruebe varios binwidths (tanto
pequeños como grandes) hasta hallar uno que le parezca útil. Coloque nombre al gráfico 
y a los ejes.

```{r}
ggplot(data = pequenos) +
  geom_histogram(mapping = aes(x = quilate), binwidth = 0.6)+
  labs(
    title = "Distribucion de los diamantes segun los quilates",
    x = "Quilates", # Ajusta nombre del eje x
    y = "Cantidad de diamantes") # Ajusta nombre del eje y
```

c. Cuál intervalo en su histograma es el más común?
El intervalo más común es de 0 a 3. 
```{r}
pequenos |> 
  count(cut_width(quilate, 0.6)) #el intervalo mas frecuente es el segundo dado que contiene
```



d. Cree un gráfico geom_freqpoly() donde pueda visualizar el histograma por corte.

```{r}
ggplot(data = pequenos, mapping = aes(x = quilate, colour = corte)) +
  geom_freqpoly(binwidth = 0.1)
```

```{r}
pequenos |> 
  count(cut_width(quilate, 0.1))
```
 # (). Excluye el valor  []. Incluye el valor. 

e. Redacte un párrafo en donde resuma los hallazgos o información relevante obtenida
por medio de las preguntas y visualizaciones anteriores.

#En el gráfico #1 la mayoría de diamantes se distribuyen en el segundo intervalo y la menor cantidad de diamantes en el último intervalo. 

# En el gráfico #2 la mayoría de diamantes se distributen en el segundo intervalo, sin embargo este calculo se realizó por quilate no por corte

### Valores típicos

Tanto en gráficos de barra como en histogramas, las barras altas muestran los valores 
más comunes de una variable y las barras más cortas muestran valores menos comunes. 
Espacios que no tienen barras revelan valores que no fueron observados en los datos.
Para convertir esta información en preguntas útiles, busca cosas que sean inesperadas:

- ¿Qué valores son los más comunes? ¿Por qué?

- ¿Qué valores son infrecuentes? ¿Por qué? ¿Cumple esto tus expectativas?

- ¿Puedes ver patrones inusuales? ¿Qué podría explicarlos?

Por ejemplo, el siguiente histograma sugiere varias observaciones interesantes:

```{r}
ggplot(data = pequenos, mapping = aes(x = quilate)) +
  geom_histogram(binwidth = 0.01) # +
  #scale_x_continuous(breaks = seq(0, 3, by = 0.5)) + # ajustar marcas de escala en x
  #scale_y_continuous(breaks = seq(0, 2700, by = 500)) # ajustar marcas de escala en y
```
 
Parece haber más diamantes en quilates completos y fracciones comunes de quilates.

Estas son observaciones que podemos empezar a hacer y que son parte natural del análisis exploratorio de datos. A veces la respuesta la podemos encontrar directamente
de realizar asociaciones en los datos, en otros casos tendremos que indagar más al
respecto y entender cómo se tomaron esos datos, cómo se calcularon, o pedir más
información para hacer otro tipo de inferencias.

### Valores inusuales

Los valores atípicos, conocidos en inglés como outliers, son puntos en los datos 
que parecen no ajustarse al patrón. Algunas veces dichos valores atípicos son 
errores cometidos durante la ingesta de datos; otras veces sugieren nueva información. 
Cuando tenemos una gran cantidad de datos, es difícil identificar los valores atípicos 
en un histograma. Por ejemplo, toma la distribución de la variable y del set de datos de diamantes. 

La variable y mide el ancho en milímetros del diamante.

A veces la única evidencia de la existencia de valores atípicos son límites inusualmente 
anchos en el eje horizontal.

```{r}
ggplot(diamantes) + 
  geom_histogram(mapping = aes(x = y), binwidth = 0.5)
```

Hay tantas observaciones en las barras comunes que las barras infrecuentes son tan 
cortas que no es posible verlas a simple vista (aunque quizá si observas con mucha 
atención el 0 podrías encontrar algo). Para facilitar la tarea de visualizar valores 
inusuales, necesitamos acercar la imagen a los valores más pequeños del eje vertical con coord_cartesian():

```{r}
ggplot(diamantes) + 
  geom_histogram(mapping = aes(x = y), binwidth = 0.5) +
  coord_cartesian(ylim = c(0, 50)) + # limita el eje 
  scale_x_continuous(breaks = seq(0, 60, by = 5))
```

Esto nos permite ver que hay tres valores inusuales: 0, ~30, y ~60. Podemos segmentarlos
con dplyr:

```{r}
valores_inusuales <- diamantes |> 
  filter(y < 2.5 | y > 30) |>  
  arrange(y)
```

La variable y mide una de las tres dimensiones de estos diamantes en mm (milímetros). 
Sabemos que los diamantes no pueden tener una anchura de 0mm, así que estos valores 
deben ser incorrectos. También podríamos sospechar que las medidas de 31.8mm y 58.9mm 
son improbables: esos diamantes medirían más de una pulgada de largo, ¡pero no cuestan 
cientos de miles de dólares!

Es un buen hábito repetir tu análisis con y sin los valores inusuales. Si tienen 
un efecto mínimo en los resultados y no puedes descubrir por qué están en los datos, es razonable reemplazarlos con valores ausentes y seguir adelante con tu análisis. Sin embargo, 
si tienen un efecto sustancial en tus resultados, no deberías ignorarlos sin justificación. Deberás descubrir qué los causó (p.ej., un error en la entrada de datos) y explicitar 
que los removiste en tu reporte escrito.

Práctica 2.

1. Escriba el código para remover los valores inusuales de y de los datos de 
diamantes.

```{r}
diamantes <- diamantes
 subset(diamantes, y < 2.5 | y > 30) |>
   arrange(desc(y))
```

```{r}
ggplot(diamantes) + 
  geom_histogram(mapping = aes(x = y), binwidth = 0.5)
```


2. Cuál es el promedio de x, y y z para el conjunto de datos completo, y para el conjunto
de datos sin los valores inusuales de y.

```{r}

```

3. Escriba un párrafo con alguna conclusión respecto a lo que obtuvo en el paso 2.


# Clase #13

---
title: "Análisis exploratorio de datos (continuación)"
author: "Kimberley Isabel Orozco Cornejo"
date: "2023-04-25"
output: html_document
editor_options: 
  chunk_output_type: console
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(dplyr)
library(ggplot2)
library(datos)
```

# Análisis exploratorio de datos

En la clase anterior hicimos una introducción al análisis exploratorio de datos (EDA).
Hablamos acerca de que realizar un análisis exploratorio es en su mayoría un 
proceso creativo, en el cual el lenguaje de programación R nos brinda una gran
cantidad de herramientas para ayudarnos a guiar este proceso. Hacer visualizaciones,
estadísticas y generar una gran cantidad de preguntas son partes comunes del EDA.

Aunque no hay una guía general que aplique a todos los problemas, en general hay
2 cosas que podemos tener en mente cuando hacemos nuestros EDA.

1. Cómo es la variación de los datos? 
2. Cómo es la covariación de los datos?

La primera pregunta tiene que ver con el comportamiento *dentro* de una variable. 
La segunda tiene que ver con el comportamiento *entre* variables.

El día de hoy hablaremos sobre la segunda.

```{r}
diamantes <- datos::diamantes
```

## Covariación

La covariación es la tendencia de los valores de dos o más variables a variar simultáneamente de una manera relacionada. La mejor manera de reconocer que existe covariación en ciertos datos es visualizar la relación entre dos o más variables. 
Cómo hacer esto dependerá de los tipos de variables involucradas.

Abordaremos 3 casos:

1. Dos variables continuas.
2. Una variable categórica y una continua.
3. Dos variables categóricas.

### Dos variables continuas

En las clases anteriores ya aprendimos una manera muy buena de visualizar la covariación 
entre dos variables continuas: dibujar un diagrama de dispersión (o scatterplot) con 
geom_point(). En este caso, podemos identificar la covariación como un patrón en los 
puntos. 

Por ejemplo, si tomamos el quilate y el precio de los diamantes y graficamos su
relación obtenemos lo siguiente:

```{r}
ggplot(data = diamantes) +
  geom_point(mapping = aes(x = quilate, y = precio))
```

Podíamos también, usar la geometría geom_smooth() para visualizar la línea suavizada.

```{r}
ggplot(data = diamantes) +
  geom_smooth(mapping = aes(x = quilate, y = precio))
```

Otra opción es utilizar la geometría de línea geom_line(), que conecta los puntos. 
No obstante,si hay muchos puntos esta gráfica puede tener mucho "ruido" de manera 
que puede no ser tan fácil de interpretar.

```{r}
ggplot(data = diamantes) +
  geom_smooth(mapping = aes(x = quilate, y = precio))
```

Recordemos que es muy útil en muchos casos combinar 2 o más geometrías en un 
mismo gráfico, ya que esto puede ayudar a que nuestros gráficos sean más entendibles.

### Una variable categórica y una continua.

Es común querer explorar la distribución de una variable continua agrupada por una 
variable categórica. Hay distintas geometrías que podemos utilizar para observar esta
relación. Una de ellas la introdujimos la semana anterior cuando aprendimos sobre
geom_freqpoly.

Por ejemplo, si queremos explorar cómo varía el precio dependiendo de la calidad 
de un diamante, podíamos visualizarlo así:

```{r}
ggplot(data = diamantes) + 
  geom_freqpoly(mapping = aes(x = precio, color = corte), binwidth = 500)
```

Por defecto, la altura (eje y) está dada por la cuenta total. Eso significa que si 
uno de los grupos es mucho más pequeño que los demás, será difícil ver las diferencias
en altura de las distribuciones.

Otro tipo de geometría muy útil para observar la relación entre una variable categórica
y una continua es geom_boxplot(), que nos permite crear diagramas de caja (boxplot).

Un diagrama de caja es un tipo de representación visual para la distribución de 
valores que es popular entre las personas que se dedican a la estadística.

Veamos cómo sería para crear la distribución de la variable precio en relación con 
el corte usando geom_boxplot():

```{r}
ggplot(data = diamantes) +
  geom_boxplot(mapping = aes(x = corte, y = precio)) 
```

Observe que en si colocamos la variable continua en x y la categórica en x, el
diagrama aparece "volteado":

```{r}
ggplot(data = diamantes) +
  geom_boxplot(mapping = aes(x = precio, y = corte)) 
```

Si bien vemos mucha menos información sobre la distribución, los diagramas de caja 
son más compactos, lo que hace que sea más fácil compararlos (y presentar más en 
un mismo gráfico).

Ya que sabemos cómo crear un boxplot, vamos a aprender cómo interpretarlo. Empezaremos
por recordar qué es un percentil. (Ver presentación)

Cada diagrama de caja está integrado por:

- Una caja que comprende desde el percentil 25 de la distribución hasta el percentil 75, 
distancia que se conoce como rango intercuartil ( interquartile range o IQR en inglés). 
En el centro de la caja se encuentra una línea que señala la mediana (es decir, el 
percentil 50), de la distribución. Estas tres líneas nos darán una idea sobre la 
dispersión de la distribución, así como también nos mostrarán si la distribución 
es simétrica en torno a la mediana o si está sesgada hacia uno de los lados.

- Los puntos que representan observaciones que se encuentran a más de 1.5 veces el 
IQR a partir de cualquier borde de la caja. Estos puntos son los llamado "outliers"
o inusuales en los datos, de manera que son graficados individualmente.

- Una línea (o bigote) que se extiende a partir de cada borde de la caja hasta el
punto más lejano de la distribución que no sea considerado como un valor atípico.

Práctica 1

1. Cuál de los cortes tiene mayor mediana de precio? Cuál tiene menor mediana?

Los cortes premium y regular, tiene una 
2. Cuál de los cortes parece tener más dispersión en su precio? Cuál parece tener
menor dispersión?

```{r}

```

### Dos variables categóricas

Para visualizar la variación entre 2 variables categóricas, podemos contar el número 
de observaciones de cada combinación. Una manera de hacerlo es empleando la función 
integrada geom_count() (del inglés contar):

Por ejemplo, suponga que queremos observar la relación entre las variables corte
y color.

Una manera de hacerlo es así:
```{r}
ggplot(data = diamantes) +
  geom_count(mapping = aes(x = corte, y = color))
```

El tamaño de cada círculo en la gráfica muestra cuántas observaciones corresponden 
a cada combinación de valores. La covariación lucirá como una correlación fuerte 
entre valores específicos de x y y.

Si queremos obtener los valores específicos para cada punto, podemos obtener la
información usando la función count de dplyr, así:

```{r}
tabla_corte_color <- diamantes |> 
  count(color, corte)
```

Observe que esto nos crea una columna n con la cuenta para cada pareja de variables
categóricas.

Una manera similar de visualizar esta información es por medio de lo que se conoce 
como un heatmap. Para crear un heatmap para 2 variables categóricas, podemos
usar la geometría geom_tile():

```{r}
ggplot(data = tabla_corte_color) +
  geom_tile(mapping = aes(x = color, y = corte, fill = n))
```

Acá debemos pasar 3 argumentos: x y y indican las variables categóricas a graficar,
y el argumento fill debe tener el nombre de la columna que tiene el conteo a graficar. 
Observe que a más oscuro es el cuadrito, dicha combinación tiene menos observaciones.

Práctica 2.

A partir del heatmap anterior conteste lo siguiente:

a. Cuál combinación de corte y color es más común? 


b. Cuál es menos común?


Si queremos añadir el número a cada cuadro del heatmap, podemos hacerlo añadiendo
una capa con geom_text, en donde en lugar de fill, vamos a colocar un "label":

```{r}
ggplot(data = tabla_corte_color) +
  geom_tile(mapping = aes(x = color, y = corte, fill = n)) +
  geom_text(mapping = aes(x = color, y = corte, label = n), color = "white", size = 3)
```

### Consejos

En un análisis exploratorio de datos, es válido explorar muchas posibilidades
al inicio. Si haces un gráfico que no es claro o del cual no puedes extraer 
información relevante, lo mejor tal vez es dejarlo por fuera.

La personalización de los ejes, títulos, nombres es una parte importante de tener
en cuenta a la hora de construir nuestros gráficos.

También, en nuestros análisis es importante hacer referencias a los gráficos que
construimos, de manera que sirvan el propósito para el cual los estamos creando.

Práctica 3

1. Vamos a utilizar un dataset con información sobre medidas de tamaño de 
pinguinos adultos.

```{r}
pinguinos <- datos::pinguinos
```

2. Explore la covariación en este conjunto de datos, recuerde probar varios gráficos 
y variables y extraiga al menos 4 observaciones respecto a covariación en este 
conjunto de datos.




