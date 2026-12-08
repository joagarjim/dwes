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
