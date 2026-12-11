# Unidad 5. Acceso a datos y aplicaciones CRUD con PHP

## Presentación

En las unidades anteriores aprendimos a generar páginas con PHP, organizar código con clases, validar formularios y mantener información entre peticiones mediante sesiones. En esta unidad incorporaremos una base de datos para guardar la información que la aplicación necesita conservar.

Imagina que tienes un catálogo de una tienda informática y necesitas cambiar el precio de un teclado. Si los productos están escritos en un array dentro del código PHP, tendrías que editar ese archivo. Construiremos un **gestor de productos** que permita cambiar el precio desde el navegador y guardar el cambio en **MySQL**. Utilizaremos **PDO** para acceder a la base de datos desde PHP y seguiremos trabajando con nuestro entorno Docker.

El gestor permitirá dar de alta, consultar, modificar y eliminar productos. Estas cuatro operaciones se conocen como **CRUD**, por sus siglas en inglés (*Create, Read, Update, Delete*). En la siguiente unidad retomaremos el mismo problema con Laravel.

!!! question "Pregunta inicial"
    Cambias el precio de un teclado desde el gestor y cierras el navegador. Al día siguiente, otra persona abre el catálogo y ve el precio actualizado. ¿Dónde se ha guardado el cambio y cómo llega ese dato a su navegador?

## Objetivos de aprendizaje

Al terminar la unidad serás capaz de hacer lo siguiente.

* Explicar cómo accede PHP a MySQL mediante PDO.
* Conectar PHP con MySQL y recuperar una fila o un conjunto de resultados.
* Mostrar los datos recuperados en una página web.
* Dar de alta, editar y eliminar productos mediante formularios validados y consultas preparadas.
* Utilizar una transacción para confirmar o revertir cambios relacionados.
* Explicar las ventajas de separar la lógica y la presentación, aplicar esa separación con ayuda de clases y recuperar información de sesión entre peticiones.
* Probar y documentar el código y comprobar el comportamiento de la aplicación desde el navegador.

## ¿Qué vamos a aprender?

### 1. Acceso a bases de datos desde PHP

* Función de PHP, PDO y MySQL en la aplicación.
* Primera conexión a MySQL con PDO desde el entorno Docker.

### 2. Recuperar y mostrar información

* Consultas `SELECT` y conjuntos de resultados.
* Ejemplo guiado de paso de un array de productos a un listado HTML alimentado por MySQL.

### 3. Consultas preparadas

* Preparación de la consulta y vinculación de parámetros.
* Validación del identificador y tratamiento de productos inexistentes.

### 4. Altas, modificaciones y bajas

* Formularios y validación en el servidor.
* Operaciones `INSERT`, `UPDATE` y `DELETE` con PDO y redirección después de un POST.

### 5. Integridad y transacciones

* Confirmación y reversión de cambios relacionados.
* Ejemplo de actualización de stock y registro del movimiento en una misma transacción.

### 6. Organización, pruebas y documentación

* Separación de la lógica y las vistas, y uso de clases para organizar el acceso a datos.
* Mensajes que se conservan en sesión hasta la petición siguiente.
* Pruebas del código, comprobaciones desde el navegador y documentación de puesta en marcha.

### 7. Actividad final integradora

Aplicaremos lo aprendido en la [actividad final de la taquilla de eventos](07-actividad-final.md). Desde un panel de administración daremos de alta clientes, gestionaremos eventos y registraremos ventas de entradas con control de plazas.

## Cómo vamos a trabajar

En clase explicaremos los conceptos y analizaremos ejemplos guiados. Los ejercicios avanzarán desde una primera conexión hasta las operaciones completas del gestor. Los enunciados y las soluciones se facilitarán por separado.

## Actividad final

La actividad final se organizará en dos bloques evaluables.

* **A1. Acceso a datos y CRUD con PDO.** Explicarás cómo se conectan PHP, PDO y MySQL y construirás una aplicación que permita consultar y gestionar clientes, eventos y ventas de entradas en MySQL.
* **A2. Organización y comprobación del CRUD.** Separarás la lógica y la presentación, utilizarás clases y sesiones, y documentarás las pruebas del código y de la aplicación.

## Relación con los resultados de aprendizaje y criterios de evaluación

**RA6.** Desarrolla aplicaciones web de acceso a almacenes de datos, aplicando medidas para mantener la seguridad y la integridad de la información.

**RA5.** Desarrolla aplicaciones web identificando y aplicando mecanismos para separar el código de presentación de la lógica de negocio.

| Objetivo de aprendizaje | RA y CE | Bloque evaluable |
| --- | --- | --- |
| Explicar cómo accede PHP a MySQL mediante PDO. | RA6.a | A1 |
| Establecer una conexión desde PHP con MySQL. | RA6.b | A1 |
| Recuperar un registro o un conjunto de registros mediante consultas SQL. | RA6.c | A1 |
| Publicar en el navegador la información recuperada. | RA6.d | A1 |
| Manejar en PHP el conjunto de filas devuelto por una consulta. | RA6.e | A1 |
| Dar de alta, editar y eliminar registros usando formularios validados y consultas preparadas. | RA6.f | A1 |
| Comprobar que una transacción confirma o revierte juntos los cambios relacionados. | RA6 (integridad de la información) | A1 |
| Explicar las ventajas de separar la presentación y la lógica de negocio. | RA5.a | A2 |
| Separar la lógica de negocio y mostrar mediante la sesión un aviso tras redirigir al listado. | RA5.f | A2 |
| Aplicar principios de POO al organizar el acceso a datos en una clase con una responsabilidad definida. | RA5.g | A2 |
| Probar y documentar el código, por ejemplo, la validación con datos válidos e inválidos. | RA5.h | A2 |
| Verificar el funcionamiento del gestor desde el navegador y documentar su puesta en marcha y las pruebas. | RA6.g | A2 |

## Referencias

* [Aitor Medrano y Luis Alemañ: Acceso a datos](https://aitor-medrano.github.io/dwes2122/06accesoDatos.html).
* [Manual de PHP: PDO](https://www.php.net/manual/es/book.pdo.php).
* [Manual de PHP: consultas preparadas](https://www.php.net/manual/es/pdo.prepared-statements.php).
* [Manual de PHP: transacciones y confirmación automática](https://www.php.net/manual/es/pdo.transactions.php).

## Autoría y licencia

Material elaborado por **Joaquín García** para el módulo de **Desarrollo Web en Entorno Servidor** de 2.º DAW del **IES Portada Alta**.

La unidad toma como referencia los apuntes de *Desarrollo Web en Entorno Servidor*, elaborados por **Aitor Medrano** y **Luis Alemañ**, y la documentación oficial de PHP.

Este material se distribuye bajo licencia **Creative Commons Reconocimiento-NoComercial-CompartirIgual (CC BY-NC-SA)**.
