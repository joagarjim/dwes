# 4. Altas, modificaciones y bajas

Hasta ahora el catálogo consulta y muestra productos. Vamos a añadir tres acciones: **Nuevo producto**, **Editar** y **Eliminar**. Seguiremos usando la misma tabla y los mismos contenedores.

| Acción | Petición desde el navegador | Instrucción SQL |
| --- | --- | --- |
| Abrir el formulario de alta | GET | El formulario se abre vacío. |
| Abrir el formulario de edición | GET con el identificador | `SELECT` para cargar los datos actuales. |
| Guardar un alta | POST con los campos del formulario | `INSERT`. MySQL asigna el identificador. |
| Guardar una edición | POST con los campos y el identificador | `UPDATE ... WHERE id = :id`. |
| Abrir la confirmación de baja | GET con el identificador | `SELECT` para mostrar el producto. |
| Confirmar la baja | POST con el identificador | `DELETE ... WHERE id = :id`. |

Los enlaces abren páginas. Los formularios con POST hacen los cambios. Después de guardar o eliminar correctamente, PHP responde con una **redirección 303** y el navegador vuelve al catálogo mediante GET. Si recargamos ese catálogo, se repite el GET del listado.

## 4.1. Cuándo abrir la conexión

Cada archivo PHP tendrá su propia conexión, igual que el listado y la ficha. En el alta abrimos la conexión después de validar el formulario, justo antes del `INSERT`. En edición y baja la necesitamos también al abrir la página, porque tenemos que consultar el producto seleccionado. Más adelante reuniremos esa conexión en un único archivo.

## 4.2. Añadir las acciones al listado

En `listado-productos.php`, añade este enlace antes de la tabla.

```html
<p><a href="nuevo-producto.php">Nuevo producto</a></p>
```

Dentro de la celda **Acciones** de cada fila, debajo del enlace **Ver**, añade lo siguiente.

```php
<a href="editar-producto.php?id=<?= (int) $producto['id'] ?>">Editar</a>

<a href="eliminar-producto.php?id=<?= (int) $producto['id'] ?>">Eliminar</a>
```

**Editar** y **Eliminar** llevan el identificador en la URL, como **Ver**. El enlace **Eliminar** abre una página con los datos del producto y el botón de confirmación.

## 4.3. Dar de alta un producto

Crea `src/unidad-05/nuevo-producto.php`. Al abrir el enlace con GET, aparecen los campos vacíos. Al pulsar **Guardar**, el formulario se envía por POST a ese mismo archivo. PHP comprueba los datos, ejecuta el `INSERT` y vuelve al catálogo. MySQL asigna el identificador.

```php
<?php

$nombre = '';
$precio = '';
$stock = '';
$errores = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nombre = trim($_POST['nombre'] ?? '');
    $precio = trim($_POST['precio'] ?? '');
    $stock = trim($_POST['stock'] ?? '');
    if (strlen($nombre) < 3 || strlen($nombre) > 100) {
        $errores['nombre'] = 'Escribe un nombre de entre 3 y 100 caracteres.';
    }

    if (filter_var($precio, FILTER_VALIDATE_FLOAT) === false) {
        $errores['precio'] = 'Escribe un precio numérico.';
    }

    if (filter_var($stock, FILTER_VALIDATE_INT) === false || $stock < 0 || $stock > 10000) {
        $errores['stock'] = 'Escribe un stock entero entre 0 y 10 000.';
    }

    if ($errores === []) {
        $host = getenv('DB_HOST');
        $baseDeDatos = getenv('DB_NAME');
        $dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

        $pdo = new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'));

        $consulta = $pdo->prepare(
            'INSERT INTO productos (nombre, precio, stock)
             VALUES (:nombre, :precio, :stock)'
        );
        $consulta->execute([
            'nombre' => $nombre,
            'precio' => $precio,
            'stock' => $stock,
        ]);

        header('Location: listado-productos.php', true, 303);
        exit;
    }
}

?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Nuevo producto</title>
</head>
<body>
    <h1>Nuevo producto</h1>

    <form method="post">
        <p>
            <label for="nombre">Nombre</label>
            <input id="nombre" name="nombre"
                   value="<?= $nombre ?>">
            <br>
            <?= $errores['nombre'] ?? '' ?>
        </p>
        <p>
            <label for="precio">Precio (€)</label>
            <input id="precio" name="precio"
                   value="<?= $precio ?>">
            <br>
            <?= $errores['precio'] ?? '' ?>
        </p>
        <p>
            <label for="stock">Stock</label>
            <input id="stock" name="stock"
                   value="<?= $stock ?>">
            <br>
            <?= $errores['stock'] ?? '' ?>
        </p>
        <button type="submit">Guardar</button>
    </form>

    <p><a href="listado-productos.php">Volver al catálogo</a></p>
</body>
</html>
```

## 4.4. Modificar un producto

Crea `src/unidad-05/editar-producto.php`. El enlace **Editar** abre una URL como `editar-producto.php?id=3`. El `SELECT` recupera los datos actuales para rellenar el formulario. Como el formulario omite `action`, el POST se envía a esa misma URL y conserva el `id`. El `UPDATE` utiliza ese valor en el `WHERE` para modificar solo el producto elegido.

```php
<?php

$host = getenv('DB_HOST');
$baseDeDatos = getenv('DB_NAME');
$dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

$pdo = new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'));

$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

if (!is_int($id)) {
    http_response_code(404);
    exit('Producto no encontrado.');
}

$consulta = $pdo->prepare(
    'SELECT nombre, precio, stock FROM productos WHERE id = :id'
);
$consulta->execute(['id' => $id]);
$producto = $consulta->fetch(PDO::FETCH_ASSOC);

if ($producto === false) {
    http_response_code(404);
    exit('Producto no encontrado.');
}

$nombre = $producto['nombre'];
$precio = $producto['precio'];
$stock = $producto['stock'];
$errores = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nombre = trim($_POST['nombre'] ?? '');
    $precio = trim($_POST['precio'] ?? '');
    $stock = trim($_POST['stock'] ?? '');
    if (strlen($nombre) < 3 || strlen($nombre) > 100) {
        $errores['nombre'] = 'Escribe un nombre de entre 3 y 100 caracteres.';
    }

    if (filter_var($precio, FILTER_VALIDATE_FLOAT) === false) {
        $errores['precio'] = 'Escribe un precio numérico.';
    }

    if (filter_var($stock, FILTER_VALIDATE_INT) === false || $stock < 0 || $stock > 10000) {
        $errores['stock'] = 'Escribe un stock entero entre 0 y 10 000.';
    }

    if ($errores === []) {
        $consulta = $pdo->prepare(
            'UPDATE productos
             SET nombre = :nombre, precio = :precio, stock = :stock
             WHERE id = :id'
        );
        $consulta->execute([
            'nombre' => $nombre,
            'precio' => $precio,
            'stock' => $stock,
            'id' => $id,
        ]);

        header('Location: listado-productos.php', true, 303);
        exit;
    }
}

?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Editar producto</title>
</head>
<body>
    <h1>Editar producto</h1>

    <form method="post">
        <p>
            <label for="nombre">Nombre</label>
            <input id="nombre" name="nombre"
                   value="<?= $nombre ?>">
            <br>
            <?= $errores['nombre'] ?? '' ?>
        </p>
        <p>
            <label for="precio">Precio (€)</label>
            <input id="precio" name="precio"
                   value="<?= $precio ?>">
            <br>
            <?= $errores['precio'] ?? '' ?>
        </p>
        <p>
            <label for="stock">Stock</label>
            <input id="stock" name="stock"
                   value="<?= $stock ?>">
            <br>
            <?= $errores['stock'] ?? '' ?>
        </p>
        <button type="submit">Guardar</button>
    </form>

    <p><a href="listado-productos.php">Volver al catálogo</a></p>
</body>
</html>
```

### Validación y redirección

- **Validación.** Los campos HTML recogen texto. PHP comprueba tres cosas: que el nombre tenga entre 3 y 100 caracteres, que el precio pueda leerse como número decimal y que el stock sea un entero entre 0 y 10 000. `strlen($nombre)` mide la longitud en bytes. Las letras sin tilde ocupan un byte en UTF-8 y las letras acentuadas pueden ocupar más. `FILTER_VALIDATE_FLOAT` y `FILTER_VALIDATE_INT` devuelven `false` cuando el valor no tiene el formato esperado. Comparamos con `=== false` para aceptar también el cero. Al guardar el precio pasamos el texto comprobado a la columna `DECIMAL(8, 2)`.
- **Redirección.** `header()` se llama antes de emitir HTML. `exit` termina el script después de enviar la redirección.

Cada campo tiene su propio `if`. Así, si fallan el precio y el stock, los dos mensajes se añaden a `$errores`. Bajo cada campo se muestra su mensaje mediante `?? ''`. Solo se guarda si `$errores === []`.

En estos ejemplos locales los valores se muestran directamente. Si contienen comillas o etiquetas HTML, el navegador puede interpretarlas al mostrar la página.


## 4.5. Confirmar y eliminar un producto

Crea `src/unidad-05/eliminar-producto.php`. El mismo archivo atiende dos peticiones.

1. Al pulsar **Eliminar** en el catálogo, llega un **GET** con el `id` en la URL. PHP busca el producto y enseña su nombre para que puedas comprobar qué vas a eliminar.
2. Al pulsar **Confirmar eliminación**, el formulario envía un **POST** con el `id` en un campo oculto. PHP ejecuta el `DELETE` y vuelve al catálogo mediante una redirección 303. **Cancelar** es un enlace que vuelve directamente al listado.

```php
<?php

$host = getenv('DB_HOST');
$baseDeDatos = getenv('DB_NAME');
$dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

$pdo = new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'));

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $id = filter_input(INPUT_POST, 'id', FILTER_VALIDATE_INT);

    if (!is_int($id)) {
        http_response_code(400);
        exit('Falta el identificador del producto.');
    }

    $consulta = $pdo->prepare('DELETE FROM productos WHERE id = :id');
    $consulta->execute(['id' => $id]);

    header('Location: listado-productos.php', true, 303);
    exit;
}

$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

if (!is_int($id)) {
    http_response_code(404);
    exit('Producto no encontrado.');
}

$consulta = $pdo->prepare('SELECT nombre FROM productos WHERE id = :id');
$consulta->execute(['id' => $id]);
$producto = $consulta->fetch(PDO::FETCH_ASSOC);

if ($producto === false) {
    http_response_code(404);
    exit('Producto no encontrado.');
}
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Eliminar producto</title>
</head>
<body>
    <h1>Eliminar producto</h1>
    <p>¿Quieres eliminar «<?= $producto['nombre'] ?>»?</p>

    <form method="post" action="eliminar-producto.php">
        <input type="hidden" name="id" value="<?= $id ?>">
        <button type="submit">Confirmar eliminación</button>
    </form>

    <p><a href="listado-productos.php">Cancelar</a></p>
</body>
</html>
```

El `exit` que hay después de la redirección termina el POST. Si llegamos desde el enlace del catálogo, el código continúa hasta el `SELECT` y el formulario. El campo oculto conserva el identificador para enviarlo en el POST. Si el producto ya se ha eliminado entre la confirmación y el envío, el `DELETE` afecta a cero filas y volvemos igualmente al catálogo.

## Practica lo aprendido

Realiza el [ejercicio 4 · Gestionar los productos del catálogo](actividades.md#ejercicio-4-gestionar-los-productos-del-catalogo).

## Relación con los criterios de evaluación

| Criterio | Evidencia |
| --- | --- |
| **RA6.c, d** | Recuperar el producto y precargar sus datos en el formulario de edición. |
| **RA6.f** | Guardar altas, modificaciones y bajas mediante consultas preparadas. |

## Referencias

* [Manual de PHP: PDO::prepare](https://www.php.net/manual/es/pdo.prepare.php).
* [Manual de PHP: PDOStatement::execute](https://www.php.net/manual/es/pdostatement.execute.php).
* [Manual de PHP: header](https://www.php.net/manual/es/function.header.php).

## Autoría y licencia

Material elaborado por **Joaquín García** para **Desarrollo Web en Entorno Servidor** de 2.º DAW del **IES Portada Alta**.

Este material se distribuye bajo licencia **Creative Commons Reconocimiento-NoComercial-CompartirIgual (CC BY-NC-SA)**.
