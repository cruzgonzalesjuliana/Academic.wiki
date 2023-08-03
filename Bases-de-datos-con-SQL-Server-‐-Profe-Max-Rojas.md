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

### Float:

- Se usa para guardar valores numéricos enteros. 



Clase # 3

2023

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


3. Operadores relacionales
4. Borrar registros (delete)
5. Actualizar registros

(update)

6. -Comentarios en codigo
7. Valores null (is null)

Clase # 4
Clase # 5
Clase # 6
Clase # 7

Clase # 8
Clase # 9
Clase # 10

Procedimiento almacenado