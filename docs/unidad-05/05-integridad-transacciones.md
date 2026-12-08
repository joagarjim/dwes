# 5. Integridad y transacciones

En el catálogo del bloque 4, el monitor tiene **7 unidades**. A partir de ahora guardaremos también un historial de movimientos de stock. Empezaremos con un movimiento inicial de **7** y simularemos que llegan **5 unidades más** y después salen **3**.

Cuando el usuario confirma la entrada, PHP tiene que ejecutar dos instrucciones SQL. La primera suma 5 al stock del monitor. La segunda guarda un movimiento de 5. Si solo se guarda el primer cambio, el catálogo diría que hay 12 monitores y el historial seguiría mostrando 7. Usaremos una **transacción** para que las dos escrituras se confirmen juntas.

## 5.1. Preparar la tabla y los movimientos iniciales

### Abrir la consola de MySQL

1. Abre PowerShell en la carpeta del proyecto, donde está `compose.yaml`. Con Docker Desktop abierto, ejecuta:

    ```powershell
    docker compose up -d
    docker compose exec db mysql -u tienda_app -p tienda
    ```

2. Cuando aparezca `Enter password:`, escribe la contraseña de `tienda_app` y pulsa Enter. En el entorno de la unidad es `tienda_local`. Mientras escribes la contraseña, la consola no muestra caracteres.
3. Cuando veas `mysql>`, pega el SQL que aparece a continuación. Para volver a PowerShell, escribe `exit` y pulsa Enter.

### Crear la tabla y cargar los datos

Ejecuta este SQL en la consola de MySQL antes de probar la página PHP.

```sql
USE tienda;

CREATE TABLE IF NOT EXISTS movimientos_stock (
    id INT AUTO_INCREMENT,
    producto_id INT NOT NULL,
    cantidad INT NOT NULL,
    fecha DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT pk_movimientos_stock PRIMARY KEY (id),
    CONSTRAINT fk_movimientos_stock_producto
        FOREIGN KEY (producto_id) REFERENCES productos (id)
        ON DELETE RESTRICT,
    CONSTRAINT chk_movimientos_stock_cantidad CHECK (cantidad <> 0)
) ENGINE=InnoDB;

INSERT INTO movimientos_stock (producto_id, cantidad)
SELECT p.id, p.stock
FROM productos AS p
WHERE p.stock > 0
  AND NOT EXISTS (
      SELECT 1
      FROM movimientos_stock AS m
      WHERE m.producto_id = p.id
  );
```

- `producto_id` identifica el producto al que pertenece cada movimiento. Un mismo producto puede tener varios movimientos.
- `cantidad` guarda la variación con signo. Un número positivo representa una entrada y uno negativo, una salida. La fecha se rellena automáticamente.
- `INSERT ... SELECT` crea un movimiento inicial con el stock que ya tiene cada producto. `NOT EXISTS` exige que ese producto todavía carezca de movimientos. Este paso de preparación conserva el stock de la tabla `productos`.
- `ON DELETE RESTRICT` impide borrar un producto que tenga historial. Al probar la baja del bloque anterior, usa un producto nuevo al que todavía no hayas añadido movimientos.

### Si ya creaste la tabla en la versión anterior

`CREATE TABLE IF NOT EXISTS` crea la tabla si falta. Si la tabla ya existe, conserva su definición anterior. Comprueba qué restricción tiene desde la consola `mysql>`:

```sql
SHOW CREATE TABLE movimientos_stock;
```

- Si aparece `CHECK (cantidad <> 0)`, la tabla ya admite entradas y salidas.
- Si aparece `CHECK (cantidad > 0)`, aplica este cambio **una sola vez**. La tabla conserva los movimientos que ya estaban guardados.

```sql
ALTER TABLE movimientos_stock
    DROP CHECK chk_movimientos_stock_cantidad,
    ADD CONSTRAINT chk_movimientos_stock_cantidad CHECK (cantidad <> 0);
```

Vuelve a ejecutar `SHOW CREATE TABLE movimientos_stock;` y comprueba que ahora figura `cantidad <> 0`.

**Cómo reconocer este fallo.** Si las entradas funcionan pero una salida de 10 con 70 unidades disponibles deja el stock en 70 y no añade ninguna fila, revisa la restricción. Con `cantidad > 0`, el `UPDATE` puede llegar a restar las 10 unidades dentro de la transacción, pero el `INSERT` de `-10` falla. El `catch` llama a `rollBack()` y deshace también la resta. Desde PowerShell puedes buscar el nombre de la restricción en el registro:

```powershell
docker compose logs --tail 30 apache_php | Select-String 'chk_movimientos_stock_cantidad'
```

Tras aplicar el cambio, repite la salida. Si partías de **70 unidades**, el stock debe quedar en **60** y el historial debe mostrar **−10**.

Con los datos originales, el historial empieza con **Teclado +12**, **Ratón +20** y **Monitor +7**. Si tu catálogo ya ha cambiado, la consulta toma los valores actuales. Para seguir los números de este ejemplo, parte del catálogo de prueba original.

## 5.2. Abrir, confirmar y deshacer una transacción

Sin una transacción explícita, MySQL normalmente confirma cada sentencia por separado. Con InnoDB podemos agrupar varias escrituras y decidir al final qué hacer con ellas. Las dos sentencias deben ejecutarse con **el mismo objeto PDO**.

| Método | Qué hace en esta práctica |
| --- | --- |
| `beginTransaction()` | Abre la transacción antes de modificar el stock. |
| `commit()` | Confirma el cambio de stock y el nuevo movimiento. |
| `rollBack()` | Deshace los cambios pendientes si algo falla. |

El `CREATE TABLE` se ejecuta en la preparación. En MySQL, crear una tabla dentro de una transacción puede provocar una confirmación implícita. En el ejemplo PHP agrupamos solo el `UPDATE` y el `INSERT`.

## 5.3. Registrar entradas y salidas desde el catálogo

En `listado-productos.php`, añade una columna **Movimientos** después de **Acciones**. **Nuevo producto** sigue encima de la tabla porque crea un producto. **Movimientos de stock** aparece en cada fila porque modifica las existencias de ese producto.

Añade esta cabecera justo después de la de **Acciones**.

```html
<th scope="col">Movimientos</th>
```

Dentro del `foreach`, añade esta celda justo después de la celda con los enlaces **Ver**, **Editar** y **Eliminar**.

```php
<td>
    <a href="entrada-stock.php?id=<?= (int) $producto['id'] ?>">
        Movimientos de stock
    </a>
</td>
```

Al pulsar **Movimientos de stock** en la fila del monitor, el navegador abre `entrada-stock.php?id=3`. El stock cambia cuando se envía el formulario de esa página por POST.

Crea `src/unidad-05/entrada-stock.php`. Al abrirlo por GET, muestra el stock actual y, debajo del formulario, el historial del producto. Al enviar el formulario por POST, suma o resta las unidades y registra el movimiento. La conexión sigue dentro del fichero, como en el bloque 4.

```php
<?php

$id = filter_var($_GET['id'] ?? '', FILTER_VALIDATE_INT);

if (!is_int($id)) {
    http_response_code(404);
    exit('Producto no encontrado.');
}

$host = getenv('DB_HOST');
$baseDeDatos = getenv('DB_NAME');
$dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

$pdo = new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'), [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
]);

$consulta = $pdo->prepare('SELECT nombre, stock FROM productos WHERE id = :id');
$consulta->execute(['id' => $id]);
$producto = $consulta->fetch(PDO::FETCH_ASSOC);

if ($producto === false) {
    http_response_code(404);
    exit('Producto no encontrado.');
}

$error = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $tipo = $_POST['tipo'] ?? '';
    $cantidad = filter_var($_POST['cantidad'] ?? '', FILTER_VALIDATE_INT);

    if (!is_int($cantidad) || $cantidad < 1) {
        $error = 'Escribe una cantidad entera mayor que cero.';
    } elseif ($tipo !== 'entrada' && $tipo !== 'salida') {
        $error = 'Selecciona entrada o salida.';
    } else {
        $variacion = $tipo === 'salida' ? -$cantidad : $cantidad;
        $stockMinimo = $tipo === 'salida' ? $cantidad : 0;

        try {
            $pdo->beginTransaction();

            $actualizar = $pdo->prepare(
                'UPDATE productos
                 SET stock = stock + :variacion
                 WHERE id = :id AND stock >= :stock_minimo'
            );
            $actualizar->execute([
                'variacion' => $variacion,
                'id' => $id,
                'stock_minimo' => $stockMinimo,
            ]);

            if ($actualizar->rowCount() === 0) {
                $pdo->rollBack();
                $error = 'No se ha podido actualizar el stock. Comprueba las existencias.';
            } else {
                // Para la prueba de rollback, descomenta la siguiente línea.
                // throw new RuntimeException('Fallo de prueba.');

                $registrar = $pdo->prepare(
                    'INSERT INTO movimientos_stock (producto_id, cantidad)
                     VALUES (:id, :cantidad)'
                );
                $registrar->execute(['id' => $id, 'cantidad' => $variacion]);

                $pdo->commit();

                header('Location: entrada-stock.php?id=' . $id, true, 303);
                exit;
            }
        } catch (Exception $excepcion) {
            if ($pdo->inTransaction()) {
                $pdo->rollBack();
            }

            error_log($excepcion->getMessage());
            $error = 'No se ha podido registrar el movimiento de stock.';
        }
    }
}

$consultaMovimientos = $pdo->prepare(
    'SELECT fecha, cantidad
     FROM movimientos_stock
     WHERE producto_id = :id
     ORDER BY id'
);
$consultaMovimientos->execute(['id' => $id]);
$movimientos = $consultaMovimientos->fetchAll(PDO::FETCH_ASSOC);
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Movimientos de stock</title>
</head>
<body>
    <h1>Movimientos de stock</h1>
    <p>Producto nº <?= $id ?> · Nombre: <?= $producto['nombre'] ?> · Stock actual: <?= (int) $producto['stock'] ?></p>

    <?php if ($error !== ''): ?>
        <p><?= $error ?></p>
    <?php endif; ?>

    <form method="post">
        <label for="tipo">Tipo de movimiento</label>
        <select id="tipo" name="tipo">
            <option value="entrada">Entrada (sumar)</option>
            <option value="salida">Salida (restar)</option>
        </select>
        <label for="cantidad">Unidades</label>
        <input id="cantidad" name="cantidad">
        <button type="submit">Registrar movimiento</button>
    </form>

    <h2>Historial de movimientos</h2>

    <?php if ($movimientos === []): ?>
        <p>Este producto todavía no tiene movimientos.</p>
    <?php else: ?>
        <table>
            <thead>
                <tr>
                    <th scope="col">Fecha y hora</th>
                    <th scope="col">Variación de stock</th>
                </tr>
            </thead>
            <tbody>
                <?php foreach ($movimientos as $movimiento): ?>
                    <tr>
                        <td><?= $movimiento['fecha'] ?></td>
                        <td><?= sprintf('%+d', (int) $movimiento['cantidad']) ?></td>
                    </tr>
                <?php endforeach; ?>
            </tbody>
        </table>
    <?php endif; ?>

    <p><a href="listado-productos.php">Volver al catálogo</a></p>
</body>
</html>
```

El `SELECT` inicial recupera el producto. Si escribimos 3, PHP convierte esa cantidad en una variación de `+3` para una entrada o de `-3` para una salida. El mismo `UPDATE` suma esa variación al stock y el `INSERT` guarda ese valor en el historial.

En una salida, `stock >= :stock_minimo` exige que haya unidades suficientes en el momento del `UPDATE`. Si MySQL actualiza cero filas, revertimos la transacción y mostramos un aviso. Así, incluso si cambia el stock entre la consulta inicial y el guardado, no se puede dejar en negativo con una salida.

El formulario omite `action` para enviar el POST a la misma URL, que ya lleva el `id`. Tras el `commit()`, la redirección 303 vuelve a abrir el formulario del mismo producto mediante GET. El punto (`.`) concatena el `id` a la URL. El `SELECT` se ejecuta de nuevo y muestra el stock actualizado. Si recargas la página, vuelves a hacer un GET y el movimiento no se registra otra vez. Para regresar al listado, pulsa **Volver al catálogo**.

### Cómo se carga el historial

Después de procesar la petición, hacemos otro `SELECT` con `WHERE producto_id = :id` para recuperar solo los movimientos del producto seleccionado. `ORDER BY id` los muestra en el orden en que se registraron. Usamos `fetchAll()` porque puede haber varias filas y las recorremos con `foreach`. Si todavía no hay movimientos, mostramos un aviso.

La consulta del historial queda fuera de la transacción de escritura. Cuando el movimiento se guarda, el GET posterior al `303` vuelve a cargar el stock y el historial. Si se produce un fallo, el `catch` revierte los cambios antes de consultar el historial.

### Qué llega por GET y qué llega por POST

El enlace abre `entrada-stock.php?id=3`, así que el producto se obtiene con `$_GET['id']`. Cuando pulsamos **Registrar movimiento**, el formulario se envía por POST a esa misma URL. El identificador sigue en `$_GET['id']` y el tipo llega en `$_POST['tipo']` y la cantidad en `$_POST['cantidad']`. `?? ''` usa una cadena vacía si falta el campo y `filter_var(..., FILTER_VALIDATE_INT)` devuelve un entero si el valor es válido o `false` si falla la comprobación.

En `header()`, construimos la dirección con `'Location: entrada-stock.php?id=' . $id`. El punto une el texto con el identificador, por ejemplo `entrada-stock.php?id=3`. El navegador vuelve al formulario con una petición GET y puede mostrar el stock recién consultado.

### Qué hace el catch

Imagina que hay **70 monitores** e intentas retirar **10**. El `UPDATE` deja el stock en 60 dentro de la transacción. Ese cambio está pendiente de confirmación. Si el `INSERT` del movimiento `-10` falla y PDO lanza una excepción, PHP interrumpe el `try` y pasa directamente al `catch`. El `commit()` queda sin ejecutar.

```php
catch (Exception $excepcion) {
    if ($pdo->inTransaction()) {
        $pdo->rollBack();
    }

    error_log($excepcion->getMessage());
    $error = 'No se ha podido registrar el movimiento de stock.';
}
```

| Instrucción | Qué hace en este ejemplo |
| --- | --- |
| `catch (Exception $excepcion)` | PHP guarda en `$excepcion` el objeto que describe el fallo. Una excepción de PDO (`PDOException`) y la excepción de prueba (`RuntimeException`) se pueden capturar aquí. |
| `$pdo->inTransaction()` | Devuelve `true` si la transacción está abierta. Si el fallo ocurre al intentar abrirla y devuelve `false`, el `if` se salta el `rollBack()`. |
| `$pdo->rollBack()` | Le pide a MySQL que deshaga los cambios pendientes de esa transacción. El stock vuelve a **70** y el historial conserva las filas que ya tenía. |
| `error_log($excepcion->getMessage())` | `getMessage()` obtiene el texto de la excepción y `error_log()` lo escribe en el registro del servidor. En la prueba del apartado siguiente, el texto será «Fallo de prueba.». |
| `$error = ...` | Guarda el aviso que leerá el HTML al mostrar de nuevo el formulario. En el navegador aparece «No se ha podido registrar el movimiento de stock». |

Si intentas retirar más unidades de las que hay, el `UPDATE` se ejecuta y afecta a cero filas. Ese caso se atiende en el `if` de `rowCount()`, que deshace la transacción y muestra el aviso de existencias. El `catch` se activa cuando se lanza una excepción, como la que provocaremos en la prueba.

## 5.4. Comprobar qué ha quedado guardado

Con los datos originales, el identificador del monitor es 3. Ejecuta estas consultas después de cada prueba.

```sql
SELECT nombre, stock
FROM productos
WHERE id = 3;

SELECT cantidad, fecha
FROM movimientos_stock
WHERE producto_id = 3
ORDER BY id;
```

| Prueba | Stock del monitor | Historial |
| --- | ---: | --- |
| Tras cargar los movimientos iniciales | 7 | +7 |
| Registrar una entrada de 5 | 12 | +7, +5 |
| Intentar una salida de 3 con el fallo activado | 12 | +7, +5 |
| Volver a comentar el fallo y registrar una salida de 3 | 9 | +7, +5, −3 |
| Intentar una salida de 10 | 9 | +7, +5, −3 |

1. En **Movimientos de stock**, selecciona **Entrada (sumar)** y registra 5 unidades. La página vuelve a abrirse con stock **12** y movimientos **+7 y +5**.
2. En `entrada-stock.php`, quita temporalmente el `//` del principio de `// throw new RuntimeException('Fallo de prueba.');` y guarda el archivo. La línea está después del `UPDATE` y antes del `INSERT` para que PHP lance la excepción cuando la resta ya está pendiente de confirmación.
3. Selecciona **Salida (restar)** e introduce 3. Verás «No se ha podido registrar el movimiento de stock». Comprueba con las consultas de MySQL que el stock sigue en **12** y el historial sigue con **+7 y +5**.
4. Consulta el registro de Apache/PHP desde otra ventana de PowerShell, en la carpeta donde está `compose.yaml`.

    ```powershell
    docker compose logs --tail 30 apache_php
    ```

    Si hay muchas líneas, aplica este filtro.

    ```powershell
    docker compose logs apache_php | Select-String -SimpleMatch 'Fallo de prueba.'
    ```

    Busca una línea parecida a esta.

    ```text
    apache_php-1 | [php:notice] ... Fallo de prueba., referer: http://localhost:8080/unidad-05/entrada-stock.php?id=3
    ```

    En el registro de acceso, el intento correcto aparece como `POST 303` seguido de `GET 200`. El intento con fallo aparece como `POST 200` porque el servidor devuelve el formulario con el aviso. El `200` indica que el navegador recibió la página. Para comprobar qué pasó con los datos, usa los dos `SELECT`. La línea «Fallo de prueba.» del registro confirma que el `catch` llegó a ejecutar `error_log()`.
5. **Vuelve a comentar** la línea del fallo y repite la salida de 3. El stock pasa a **9** y el historial muestra **−3**.
6. Intenta retirar **10** unidades. Aparece un aviso porque hay 9 disponibles. Comprueba que el stock sigue en **9** y que el historial tiene los mismos tres movimientos.

Para estas pruebas, cambia el stock del monitor desde **Movimientos de stock**. La pantalla de edición del bloque 4 también permite cambiarlo, pero esa operación todavía no añade un movimiento al historial.

## Practica lo aprendido

Realiza el [ejercicio 5 · Registrar entradas y salidas de stock](actividades.md#ejercicio-5-registrar-entradas-y-salidas-de-stock).

## Relación con los criterios de evaluación

| Criterio | Evidencia |
| --- | --- |
| **RA6.f** | Actualizar el stock y guardar el movimiento en la base de datos. |
| **RA6** · Integridad de los datos | Comprobar que ambas escrituras se confirman juntas y que, si se interrumpe la operación, el stock conserva su valor anterior. |

## Referencias

* [Manual de PHP: transacciones y confirmación automática](https://www.php.net/manual/es/pdo.transactions.php).
* [Manual de MySQL: autocommit, commit y rollback en InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-autocommit-commit-rollback.html).

## Autoría y licencia

Material elaborado por **Joaquín García** para **Desarrollo Web en Entorno Servidor** de 2.º DAW del **IES Portada Alta**.

Este material se distribuye bajo licencia **Creative Commons Reconocimiento-NoComercial-CompartirIgual (CC BY-NC-SA)**.
