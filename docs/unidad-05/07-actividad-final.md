# 7. Actividad final integradora. Taquilla de eventos

Trabajas en la taquilla de un centro cultural que organiza conciertos, obras de teatro y sesiones de cine. Cuando una persona quiere entradas, el personal busca su ficha de cliente o la da de alta, selecciona el evento y registra cuántas entradas compra. Antes de confirmar la venta, la aplicación comprueba que quedan plazas suficientes.

Construye una aplicación de **administración** con PHP, PDO y MySQL en el entorno Docker de la unidad. Trabaja en `src/unidad-05/taquilla/` y utiliza `index.php` como punto de entrada. El personal de taquilla realiza todas las operaciones tras iniciar sesión.

## A1. Acceso a datos, CRUD y transacciones

### 1. Preparar la base de datos

Crea una base de datos para la taquilla y un fichero `taquilla.sql` con las tablas, las relaciones y los datos de prueba. Configura PDO en `conexion.php` a partir de las variables de entorno de Docker. En un volumen nuevo, usa el mismo nombre de base en `MYSQL_DATABASE` y `DB_NAME`. Si reutilizas un MySQL inicializado, crea la base y concede los permisos al usuario de la aplicación.

| Tabla | Datos mínimos |
| --- | --- |
| `clientes` | ID, nombre y correo electrónico único. |
| `eventos` | ID, título, tipo de evento, fecha, precio por entrada, aforo y plazas disponibles. Al crear un evento, las plazas disponibles son iguales al aforo. |
| `ventas` | ID, ID del cliente, ID del evento, número de entradas, precio unitario aplicado y fecha de venta. Los dos identificadores referencian a sus tablas. |
| `usuarios` | ID, nombre de usuario único y hash de la contraseña. Incluye una cuenta de prueba para acceder a la aplicación. |

Prepara al menos dos eventos de distinto tipo. Para las pruebas, incluye **Concierto Patio Norte**, con **5 plazas disponibles**, un precio de **12,50 €** y sin ventas previas.

### 2. Dar de alta y consultar clientes

Muestra un listado con nombre y correo. Añade un formulario **Nuevo cliente** y valida en el servidor que el nombre tenga contenido y el correo sea válido. Si el correo ya existe, avisa y conserva la ficha que ya había. Tras un alta correcta, vuelve al listado de clientes.

### 3. Gestionar los eventos

- **Listar y filtrar.** Muestra los eventos ordenados por fecha. Indica el tipo, el precio y las plazas que quedan. Permite filtrar por tipo y quitar el filtro.
- **Ver.** La ficha muestra los datos del evento y el historial de ventas, con el cliente, la cantidad y el importe de cada venta. Si el ID falta, es incorrecto o el evento no existe, responde con `404`.
- **Crear.** Valida el título, el tipo, la fecha, el precio con un máximo de dos decimales y el aforo entero mayor que cero. Si hay errores, conserva los datos y muestra los mensajes junto a sus campos.
- **Editar.** Carga los valores actuales. Permite cambiar el título, el tipo, la fecha y el precio para las ventas futuras. El aforo se fija al crear el evento.
- **Eliminar.** Abre una página de confirmación y permite cancelar. Un evento sin ventas se puede eliminar al confirmar. Si ya tiene ventas, muestra un aviso y conserva el evento y su historial.

Usa consultas preparadas para las operaciones que reciben parámetros. Abre los formularios con GET y usa POST para guardar los cambios o confirmar un borrado.

### 4. Registrar una venta de entradas

En la ficha del evento, añade **Registrar venta**. El formulario permite elegir un cliente existente e introducir un número entero de entradas mayor que cero. El evento se identifica mediante la URL.

**El descuento de las plazas y el registro de la venta deben guardarse en la misma transacción.**

1. Valida el cliente, el evento y la cantidad solicitada.
2. Inicia la transacción y reduce las plazas disponibles con una actualización que solo se aplique si quedan suficientes. Comprueba que se ha actualizado una fila.
3. Registra la venta con el precio unitario aplicado en ese momento. Si se completan el descuento y el registro, confirma la transacción.
4. Si queda un número insuficiente de plazas o falla el registro, revierte cualquier cambio de la operación. Muestra un aviso y conserva el aforo disponible y el historial anteriores.

Muestra el importe de la venta como **cantidad × precio unitario de esa venta**. Si más tarde cambia el precio del evento, el historial debe seguir mostrando el precio que se aplicó.

## A2. Organización, sesión y comprobaciones

### 5. Organizar el código y proteger la taquilla

- Usa `index.php` para decidir qué acción ejecutar. Organiza los modelos y los controladores como clases y pon las vistas en ficheros PHP separados.
- Implementa **Iniciar sesión** y **Cerrar sesión**. Guarda el hash de la contraseña en MySQL y verifica el acceso con `password_verify()`.
- Comprueba en el servidor que haya sesión antes de acceder al listado y a cualquier acción de clientes, eventos o ventas. La URL directa de una acción de gestión también debe pedir el acceso.
- Tras un POST válido que guarde datos, usa una redirección `303`. Al registrar una venta, muestra su confirmación una vez mediante un mensaje de sesión en la ficha del evento.

### 6. Comprobar la aplicación paso a paso

| Prueba | Qué hay que comprobar |
| --- | --- |
| **Acceso** | Abre sin sesión una URL directa de gestión. Prueba una contraseña incorrecta y después la válida. La aplicación solo muestra el panel al identificarte. |
| **Clientes** | Crea un cliente de prueba con un correo válido. Intenta dar de alta otra ficha con el mismo correo y comprueba que aparece un aviso y queda una sola ficha. |
| **Eventos** | Prueba un alta con aforo `0` y luego corrígelo. Filtra por tipo, abre una ficha, prueba un ID inexistente y edita el título de un evento. |
| **Venta válida y precio histórico** | Vende **2 entradas** para **Concierto Patio Norte** a **12,50 €**. Deben quedar **3 plazas** y registrarse una venta de **25,00 €**. Recarga la ficha y comprueba que el aviso desaparece. Mediante **Editar**, cambia después el precio del evento a **15,00 €**. La venta anterior sigue mostrando **25,00 €**. |
| **Plazas insuficientes y últimas entradas** | Intenta vender **4 entradas** cuando quedan 3. Deben mantenerse las **3 plazas** y la única venta. Vende después las **3 entradas** restantes. Quedan **0 plazas** y aparece una segunda venta de **45,00 €**. |
| **Borrado y cierre** | Cancela el borrado de un evento sin ventas y comprueba que sigue en el listado. Confírmalo después. Intenta eliminar el concierto con ventas y comprueba que conserva el historial. Cierra sesión y prueba de nuevo una URL directa de gestión. |

## Entrega

Entrega un ZIP con **`taquilla/`**, **`taquilla.sql`** y un **PDF breve**. En el PDF incluye:

1. La URL de entrada, cómo preparar la base de datos y cómo acceder con la cuenta de prueba.
2. Una tabla con las seis pruebas, el resultado que has observado y, en las ventas, las plazas y el número de ventas antes y después.
3. El recorrido al pulsar **Registrar venta**, desde `index.php` hasta la ficha del evento. Explica qué parte valida la petición, cuál ejecuta la transacción y qué se conserva si faltan plazas.

Puedes consultar el [apartado 5 sobre transacciones](05-integridad-transacciones.md) y el [apartado 6 sobre MVC y sesiones](06-organizacion-pruebas-documentacion.md).
