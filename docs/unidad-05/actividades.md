# Actividades de la Unidad 5

## Bloque 1. Acceso a bases de datos desde PHP

### Ejercicio 1. Comprobar y diagnosticar la conexión

1. Pon en marcha los servicios y abre la página de comprobación en el navegador.
2. Cambia temporalmente `DB_NAME` del servicio `apache_php` por el nombre de una base que no exista. Aplica el cambio con `docker compose up -d apache_php` y vuelve a cargar la página.
3. Anota qué ve el usuario y qué detalle aparece en el registro del servicio web.
4. Restaura el valor original, vuelve a aplicar el cambio y comprueba que la conexión se recupera.
5. Explica en dos frases por qué el navegador utiliza `localhost:8080` y PHP utiliza `db:3306`.

[Volver al apartado 1](01-acceso-bases-datos-php.md).

## Bloque 2. Recuperar y mostrar información

### Ejercicio 2. Productos con poco stock

Crea `src/unidad-05/productos-poco-stock.php` a partir del listado del [apartado 2](02-recuperar-mostrar-informacion.md).

1. Muestra solo los productos con menos de 10 unidades. Aplica la condición en SQL.
2. Ordena el resultado por stock ascendente y, en caso de empate, por nombre.
3. Muestra el nombre y las unidades disponibles. Si no hay productos que cumplan la condición, muestra un aviso.
4. Con los datos iniciales debe aparecer solo **Monitor**, con **7** unidades. Prueba también con un límite temporal de 1 unidad y comprueba el aviso. Restaura después el límite de 10.
5. Explica qué devuelve `query()` y qué valor contiene `$productos` cuando la consulta se ejecuta correctamente y no encuentra filas.

## Bloque 3. Consultas preparadas

### Ejercicio 3. Catálogo con ficha y filtro por precio

Amplía el catálogo de `src/unidad-05/` a partir de los ejemplos de los apartados [2](02-recuperar-mostrar-informacion.md) y [3](03-consultas-preparadas.md). Trabaja con `listado-productos.php` y `ficha-producto.php`.

1. **Mostrar el catálogo.** Al abrir el listado, muestra el nombre, el precio y el stock de todos los productos, ordenados por nombre.
2. **Abrir una ficha.** Añade un enlace **Ver** en cada fila. Al pulsarlo, la ficha recibe el `id` por GET, busca el producto mediante una consulta preparada y muestra su nombre, precio y stock. Si no lo encuentra, muestra «Producto no encontrado». Añade un enlace para volver al catálogo.
3. **Añadir el filtro.** Debajo del listado, coloca un formulario con un campo numérico **Precio máximo (€)** que admita decimales y un botón **Enviar**. El formulario envía por GET el campo `precio_maximo` al propio `listado-productos.php`. Al enviarlo, muestra en la misma tabla solo los productos con un precio **estrictamente inferior** al introducido. Aplica la condición en SQL mediante una consulta preparada con un marcador. Si falta el parámetro o el campo está vacío, muestra el catálogo completo. Si llega un valor que no se puede utilizar como precio, muestra un aviso.
4. **Mostrar el resultado.** Si la consulta filtrada devuelve cero filas, muestra «No hay productos por debajo de ese precio». Deja el formulario visible para poder probar otro importe. Los productos que sí aparezcan deben conservar su enlace **Ver**.

   | Prueba con los datos iniciales | Resultado esperado |
   | --- | --- |
   | Abrir el listado sin filtro. | Aparecen **Monitor**, **Ratón** y **Teclado**, en ese orden. |
   | Pulsar **Ver** en la fila de **Monitor**. | Se abre la ficha del monitor con sus datos. |
   | Enviar `30` como precio máximo. | Aparecen **Ratón** y **Teclado**, con sus enlaces **Ver**. |
   | Enviar `24.90` como precio máximo. | Aparece **Ratón**. El teclado cuesta exactamente ese importe y queda fuera. |
   | Enviar `10` como precio máximo. | Aparece el aviso de que no hay productos por debajo de ese precio. |
   | Enviar el campo vacío. | Se muestran otra vez los tres productos. |

5. Explica por qué el listado filtrado comprueba `$productos === []` y la ficha comprueba `$producto === false`. Puedes consultar la [comparación de fetch() y fetchAll()](03-consultas-preparadas.md).

**Entrega.** Los dos archivos PHP y una comprobación del filtro con resultados y sin resultados.

## Bloque 4. Altas, modificaciones y bajas

### Ejercicio 4. Gestionar los productos del catálogo

Continúa el catálogo del ejercicio 3. En el listado añade **Nuevo producto**, **Editar** y **Eliminar**. Conserva el filtro por precio y el enlace **Ver**. Usa `nuevo-producto.php` para el alta, `editar-producto.php` para la edición y `eliminar-producto.php` para la confirmación y la baja.

1. Da de alta **Altavoz USB**, con precio **19,90 €** y stock **4**. Comprueba que aparece en el listado y que su ficha se abre.
2. Abre **Editar** en esa fila. El formulario debe mostrar los valores actuales. Cambia el precio a **21,50 €** y el stock a **8**. Comprueba el cambio en la ficha.
3. Antes de guardar una edición, prueba un nombre de dos caracteres, un precio escrito con letras y un stock fuera del intervalo de 0 a 10 000. Haz cada prueba por separado y comprueba que PHP muestra el aviso correspondiente y no guarda el cambio.
4. Abre **Eliminar** en la fila del altavoz y comprueba que la página de confirmación muestra su nombre. Pulsa **Cancelar** y verifica que el altavoz sigue en el catálogo. Vuelve a abrir la confirmación, pulsa **Confirmar eliminación** y comprueba que solo desaparece el altavoz.
5. Usa consultas preparadas al escribir en MySQL y redirige al listado después de cada operación correcta. Comprueba que al recargar el listado no se repite la operación.

[Volver al apartado 4](04-altas-modificaciones-bajas.md).

## Bloque 5. Integridad y transacciones

### Ejercicio 5. Registrar entradas y salidas de stock

Usa el catálogo del ejercicio 4 y el SQL de preparación del [apartado 5](05-integridad-transacciones.md). Con los datos originales, el monitor tiene 7 unidades y un movimiento inicial de +7.

1. Desde el listado, abre **Movimientos de stock** en la fila del monitor. Registra una **entrada de 5** y comprueba el stock y el historial.
2. Activa temporalmente la línea de fallo indicada en el bloque e intenta registrar una **salida de 3**. Localiza «Fallo de prueba.» en el registro de Apache/PHP y comprueba en MySQL el stock y los movimientos que quedan.
3. Vuelve a comentar la línea de fallo y repite la **salida de 3**. Comprueba el stock de la página y qué signo tiene el nuevo movimiento.
4. Intenta retirar **10 unidades**. Anota el aviso y comprueba si ha cambiado el stock o si se ha añadido un movimiento.
5. Explica qué resultado parcial quedaría en el paso 2 si el `UPDATE` se confirmara antes de fallar el `INSERT`. Indica qué condición del `UPDATE` evita que la salida del paso 4 deje el stock en negativo.

[Volver al apartado 5](05-integridad-transacciones.md).

## Bloque 6. Organización, pruebas y documentación

### Ejercicio 6. Integrar y comprobar el catálogo MVC

Vas a reunir en **una sola aplicación** el listado, la ficha, el filtro, el alta, la edición, el borrado, los movimientos de stock y el acceso con sesión. El resultado debe ser un catálogo completo sobre la base de datos `tienda` que puedas usar desde el navegador.

Trabaja en **`src/unidad-05/mvc/`**. Usa `index.php` como punto de entrada para los enlaces y formularios, `conexion.php` para la conexión PDO compartida y las carpetas `modelos/`, `controladores/` y `vistas/`. Organiza el acceso a datos en `ProductoModelo` y `UsuarioModelo`, y las acciones en `ProductoControlador` y `SesionControlador`. Cada vista va en su propio fichero PHP.

### Construcción paso a paso

Continúa sobre el mismo proyecto en todos los pasos. Usa los ejemplos de los apuntes y prueba cada opción antes de añadir la siguiente.

| Paso | Qué debe quedar funcionando |
| --- | --- |
| [6.1. Listar productos](06-01-listar-productos-mvc.md) | Al abrir `index.php`, el catálogo muestra el nombre, el precio y el stock de los productos guardados en MySQL. |
| [6.2. Ver la ficha](06-02-ver-producto.md) | El enlace **Ver** abre la ficha del producto elegido. Un ID inválido o inexistente devuelve un `404`. |
| [6.3. Filtrar por precio](06-03-filtrar-productos.md) | El filtro muestra los productos con precio inferior al máximo introducido. **Quitar filtro** vuelve al listado completo. |
| [6.4. Crear un producto](06-04-crear-producto.md) | **Nuevo producto** abre el formulario. Si los datos son válidos, guarda el producto y vuelve al catálogo. |
| [6.5. Modificar un producto](06-05-modificar-producto.md) | **Editar** abre un formulario con los datos actuales. El alta y la edición comparten la validación. |
| [6.6. Eliminar un producto](06-06-eliminar-producto.md) | **Eliminar** abre una confirmación. El borrado se intenta al enviar el formulario de confirmación. |
| [6.7. Registrar movimientos de stock](06-07-movimientos-stock.md) | Puedes registrar entradas y salidas. La actualización del stock y el registro en el historial se confirman juntos. |
| [6.8. Iniciar y cerrar sesión](06-08-sesion-catalogo.md) | Para usar el catálogo hay que identificarse. Al cerrar sesión, vuelve a aparecer el formulario de acceso. |

### Comprobaciones finales

Con la aplicación completa, abre [el catálogo MVC](http://localhost:8080/unidad-05/mvc/index.php) y realiza estas pruebas en orden. Puedes consultar la [guía del 6.9](06-09-comprobaciones-finales.md).

1. **Acceso.** Abre `index.php` sin sesión e introduce una contraseña incorrecta. Debe aparecer un aviso y mantenerse el formulario. Entra después con la cuenta de prueba y comprueba que se abre el listado.
2. **Alta, ficha y filtro.** Crea **Adaptador USB-C** con precio **18,50 €** y stock **8**. Abre su ficha y comprueba los datos. Filtra por **20 €** y luego por **18,50 €**. El adaptador debe aparecer con el primer filtro y quedar fuera con el segundo. Quita el filtro para seguir.
3. **Edición.** Abre el formulario de edición del adaptador y comprueba que muestra sus datos actuales. Cambia el precio a **19,90 €** e intenta guardar con un stock de **−1**. Debe aparecer el aviso y la ficha debe seguir mostrando los valores guardados. Corrige el stock a **8**, guarda y verifica el nuevo precio en la ficha.
4. **Movimientos.** Registra una **entrada de 3** y una **salida de 2** para el adaptador. El stock debe quedar en **9** y el historial debe mostrar **+3** y **−2**. Intenta sacar **10** unidades. Comprueba que siguen quedando **9** y que el intento no aparece en el historial.
5. **Borrado.** Crea **Cable HDMI de prueba**, con precio **7,50 €** y stock **2**, y déjalo sin movimientos. Abre la confirmación, cancela y comprueba que el cable sigue en el listado. Repite la operación, confirma y verifica que el cable desaparece y que el adaptador sigue en el catálogo.
6. **Cierre y acceso directo.** Copia la URL de edición del adaptador. Vuelve al listado, pulsa **Cerrar sesión** y abre la URL que copiaste. Debe aparecer el formulario de acceso. Identifícate de nuevo y comprueba que vuelves al listado.

### Entrega

- La carpeta **`mvc/`** con todos los ficheros de la aplicación.
- Un **PDF breve** con la URL de entrada, cómo preparar la cuenta de prueba y una tabla con las seis comprobaciones y el resultado que has observado en cada una. Termina con cuatro líneas donde expliques qué hacen `index.php`, el controlador, el modelo y la vista cuando pulsas **Ver**.

[Volver al apartado 6](06-organizacion-pruebas-documentacion.md).
