SQL - Profe Max Rojas

[W3school.com](http://w3school.com/)
 


# Clase # 1 
## Conceptos Generale de Base de datos SGBD

Una SBD permite el almacenamiento, manipulación y consulta de datos organizada. 

* Son independientes 
* Permite consultas complejas 
* Es de forma eficiente aunque oculta información para la persona usuaria. 

## Conceptos básicos:

Modelo de entidad relación es un Modelo Conceptual de alto nivel, representa gráficamente y de manera lógica toda la información como los datos se relacionan en tres sí.

## Tres elementos básicos: entidades, atributos y relaciones.

ENTIDAD: Es todo objeto de datos que es diferenciable de
otros objetos, ya sean abstractos o concretos.

ATRIBUTO: Permite describir a una entidad.

RELACIÓN : Describe la conexión o asociación existente entre dos o
más entidades.

* Relación 1:1
* Relación 1:N 
* Relación M:N 

## Instancias KEY:

### Key

conjunto de atributos de una entidad que identifica de manera única una instancia de
dicha entidad.

### Primary Key

Llave candidata seleccionada por el DBA como el principal medio para identificar de
manera única las instancias de una entidad.


**Una base de datos almacena su información en tablas.**
Una tabla es una estructura de datos que organiza los datos en columnas y filas; cada
columna es un campo (o atributo) y cada fila, un registro. La intersecciónde una
columna con una fila contiene un dato específico, un solo valor.

Cada campo (columna) debe tener un nombre. El nombre del campo hace referencia a la
información que almacenará.
Cada campo (columna) también debe definir el tipo de dato que almacenará.
**Las tablas forman parte de una base de datos.**

### Para ver las tablas existentes creadas por los usuarios en

`sp_tables @table_owner='dbo’;`

### Para ver la estructura de una tabla usamos el

`exec sp_columns usuarios;`

### Eliminar una tabla

`drop table usuarios;`


### Si intentamos eliminar una tabla que no existe, aparece un mensaje de error indicando tal situación y la sentencia no se
ejecuta. Para evitar este mensaje podemos agregar a la instrucción lo siguiente:

`if object_id('usuarios') is not null

drop table usuarios;`


### Crear base de datos 

`create database bd1;`

# Clase # 2

## 3. Insertar y recuperar registros de una tabla (insert into - select)

### La sintaxis básica y general de insert es la siguiente:

`insert into NOMBRETABLA (NOMBRECAMPO1, ..., NOMBRECAMPOn) values
(VALORCAMPO1, ..., VALORCAMPOn);`

### Select

select * from usuarios;

## Tipos de datos básicos

### VARCHAR: 

- Se usa para almacenar cadenas de caracteres.
- Una cadena es una secuencia de caracteres. 

### INTEGER:

- Se usa para guardar valores numéricos. Ejemplo: cantidades.

### FLOAT:

- Se usa para guardar valores numéricos enteros. 



# Clase # 3

## 1. Recuperar algunos campos (select)

`select * from NOMBRETABLA;`

Comando Go: 

  `if object_id('libros') is not null
drop table libros;
-- creamos la tabla libros
create table libros

( titulo varchar(40),
autor varchar(30),
editorial varchar(15),
precio float,
cantidad integer );

go`



## 2. Recuperar algunos registros (where)
Podemos recuperar algunos registros, sólo los que cumplan con ciertas condiciones indicadas

`select nombre, clave
from usuarios
where nombre='Marcelo’;`

## Operaciones relacionales 

### Cuatro tipos de operaciones:

* Relacionales (o de comparación)
* Aritméticos
* Concatenación
* Lógicos.

### Operadores relacionales: 

Los operadores relacionales son los siguientes:

= igual
<> distinto
> mayor
< menor
>= mayor o igual
<= menor o igual

### 3. Borrar registros (delete)

Para eliminar los registros de una tabla usamos el comando "delete":

`delete from usuarios;`

Si no queremos eliminar todos los registros, sino solamente algunos, debemos indicar cuál o
cuáles, para ello utilizamos el comando "delete" junto con la clausula "where" con la cual
establecemos la condición que deben cumplir los registros a borrar.

`delete from usuarios
where nombre='Marcelo’;`

### 4. Actualizar registros (update)

`update usuarios set clave='RealMadrid’;`

Podemos modificar algunos registros, para ello debemos establecer condiciones de selección con "where".
Por ejemplo, queremos cambiar el valor correspondiente a la clave de nuestro usuario llamado
"Federicolopez", queremos como nueva clave "Boca", necesitamos una condición "where" que afecte
solamente a este registro:

`update usuarios set clave='Boca’ where nombre='Federicolopez’;`


### 5. Comentarios en codigo

Es posible ingresar comentarios en la línea de comandos, es decir, un texto que no se ejecuta; para ello se
emplean dos guiones (--) al comienzo de la línea:


### 6. Valores null (is null). 

"Null" significa "dato desconocido" o "valor inexistente". No es lo mismo que un valor "0", una cadena vacía o una cadena
literal "null".

`create table libros(
titulo varchar(30) not null,
autor varchar(20) not null,
editorial varchar(15) null,
precio float
);`

#Clase #4

## 1. Clave primaria

Para un valor del campo clave existe solamente 

`create table usuarios(
nombre varchar(20),
clave varchar(10),
primary key(nombre) );`


## 2. Truncate table 

También podemos eliminar todos los registros de una tabla con esta función, vacía la tabla (elimina todos los registros) y conserva la
estructura de la tabla.

`truncate table libros;`

Ojo** La diferencia con "drop table" es que esta sentencia borra la tabla, "truncate table" la
vacía.

## 3. Tipo de dato (texto)

* VARCHAR: define una cadena de caracteres de longitud variable en la cual máximo variable.

* CHAR define una cadena longitud 
* TEXT 

## 4. Tipo de dato (numérico)
## 5. Tipo de dato (fecha y hora)
## 6. Ingresar algunos campos (insert into)
## 7. Valores por defecto (default)
8. Columnas calculadas (operadores
aritméticos y de concatenación)
9. Alias

Clase # 4
Clase # 5
Clase # 6
Clase # 7

Clase # 8
Clase # 9
Clase # 10

Procedimiento almacenado