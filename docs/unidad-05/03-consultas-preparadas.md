# 3. Consultas preparadas

Cada fila del catálogo tendrá un enlace **Ver**. Al pulsarlo, el navegador pide otra página PHP, `ficha-producto.php`, y le envía el identificador de esa fila. La ficha consulta MySQL por ese identificador y muestra sus datos.

## 3.0. Añadir el enlace «Ver» al listado

Abre `src/unidad-05/listado-productos.php` del apartado 2. El `SELECT` del listado ya recupera la columna `id`, así que en cada vuelta del `foreach` tenemos el identificador en `$producto['id']`.

1. Añade esta cabecera justo después de la de **Stock**, en el mismo `<tr>` del `<thead>`.

    ```html
    <th scope="col">Acciones</th>
    ```

2. Dentro del `foreach`, añade esta celda justo después de la celda del stock, antes del `</tr>`.

    ```php
    <td>
        <a href="ficha-producto.php?id=<?= (int) $producto['id'] ?>">Ver</a>
    </td>
    ```

Con el monitor, PHP sustituye `<?= (int) $producto['id'] ?>` por `3`. El navegador recibe este HTML.

```html
<a href="ficha-producto.php?id=3">Ver</a>
```

Al pulsar **Ver**, el navegador hace una petición **GET** a `ficha-producto.php?id=3`. El `?` separa el nombre del archivo de los parámetros. La parte `id=3` indica el nombre del parámetro y su valor. El enlace se resuelve en la misma carpeta que el listado porque ambos archivos PHP están en `src/unidad-05/`.

La ficha recibe ese identificador, lo lee como entero y busca la fila con `WHERE id = :id`. Para el monitor, PDO asocia el valor `3` a `:id`. Así, MySQL busca la fila cuyo `id` es 3.

## 3.1. Leer el identificador

```php
$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

if ($id === null || $id === false) {
    http_response_code(404);
    exit('Producto no encontrado.');
}
```

| Parte | Qué hace |
| --- | --- |
| `INPUT_GET` y `'id'` | Leen el parámetro `id` de la URL. |
| `FILTER_VALIDATE_INT` | Comprueba que sea un entero y, si lo es, devuelve un valor de tipo entero. |
| `null` o `false` | `null` indica que falta el parámetro. `false` indica que el valor ha fallado la validación. |
| `exit(...)` | Escribe el mensaje y termina el script antes de abrir la conexión a MySQL. |

## 3.2. Preparar, asociar el valor y ejecutar

En el listado usábamos `query()` porque el SQL estaba completo. En la ficha, el valor de `id` cambia en cada petición. Escribimos la consulta con un **marcador** y entregamos el identificador a PDO por separado.

```php
$sql = 'SELECT id, nombre, precio, stock FROM productos WHERE id = :id';

$consulta = $pdo->prepare($sql);
$consulta->bindValue(':id', $id, PDO::PARAM_INT);
$consulta->execute();

$producto = $consulta->fetch(PDO::FETCH_ASSOC);
```

| Instrucción | Cómo se lee |
| --- | --- |
| `WHERE id = :id` | El primer `id` es la columna de la tabla. `:id` es el nombre del marcador que recibirá el valor. |
| `prepare($sql)` | Prepara la consulta y devuelve el objeto con el que vamos a trabajar. |
| `bindValue(':id', $id, PDO::PARAM_INT)` | Asocia al marcador `:id` el valor de la variable PHP `$id`. La constante `PDO::PARAM_INT` indica que ese valor es un entero. |
| `execute()` | Ejecuta la consulta con el valor asociado. |
| `fetch(PDO::FETCH_ASSOC)` | Lee una fila como array asociativo. Si no encuentra ninguna, devuelve `false`. |

Si abrimos `?id=3`, el valor asociado al marcador es **3**. La consulta preparada permite que PDO trate ese valor como **dato** separado del SQL.

### Dos formas de pasar valores a una consulta preparada

Partimos de la misma consulta, con el marcador `:id`. Una vez preparada, elige una de estas dos formas de ejecutarla.

```php
$consulta = $pdo->prepare(
    'SELECT nombre, precio, stock FROM productos WHERE id = :id'
);
```

**Opción 1. Pasar el valor en el array de `execute()`.**

```php
$consulta->execute(['id' => $id]);
```

La clave `'id'` corresponde al marcador `:id` del SQL. En el array podemos escribirla sin los dos puntos. PDO recibe los valores de este array como cadenas. Esta forma es suficiente para la condición `WHERE id = :id` de la ficha.

**Opción 2. Asociar el valor con `bindValue()` y ejecutar.**

```php
$consulta->bindValue(':id', $id, PDO::PARAM_INT);
$consulta->execute();
```

Con `bindValue()` podemos indicar el tipo del valor de forma explícita. En este caso, `PDO::PARAM_INT` indica que el identificador es un entero. Después llamamos a `execute()` con los paréntesis vacíos porque el valor ya está asociado.

En el filtro por precio del ejercicio usaremos la primera forma. La clave `'precio_maximo'` corresponde al marcador `:precio_maximo` de la condición `WHERE precio < :precio_maximo`.

```php
$consulta->execute(['precio_maximo' => $precioMaximo]);
```

En ambos casos, después de ejecutar podemos leer el resultado con `fetch()` o `fetchAll()`, según necesitemos una fila o un listado.

### ¿Por qué la ficha comprueba `false` y el listado comprueba `[]`?

Usamos `PDO::FETCH_ASSOC` en los dos casos para que cada fila tenga claves como `'id'` y `'nombre'`. El método que elegimos determina cómo recibimos las filas.

| Método | Si la consulta devuelve solo el monitor | Si la consulta devuelve cero filas |
| --- | --- | --- |
| `fetch(PDO::FETCH_ASSOC)` | Una fila, por ejemplo `['id' => 3, 'nombre' => 'Monitor', ...]`. | `false` |
| `fetchAll(PDO::FETCH_ASSOC)` | Un array que contiene esa fila, por ejemplo `[['id' => 3, 'nombre' => 'Monitor', ...]]`. | `[]` |

En el **listado**, `fetchAll()` guarda todas las filas en `$productos`. Por eso comprobamos `$productos === []`. En la **ficha**, `fetch()` intenta leer una sola fila y guarda el resultado en `$producto`. Por eso comprobamos `$producto === false`. Si usáramos `=== []` en la ficha, la condición sería falsa cuando `fetch()` devolviera `false` y el código seguiría intentando mostrar un producto que no se ha encontrado.

## 3.3. Ejemplo completo. Ficha de producto

Crea `src/unidad-05/ficha-producto.php`. Utiliza el mismo `compose.yaml` y la tabla `productos` del apartado 2. Si los contenedores están parados, arráncalos con `docker compose up -d`.

```php
<?php
declare(strict_types=1);

$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

if ($id === null || $id === false) {
    http_response_code(404);
    exit('Producto no encontrado.');
}

$host = getenv('DB_HOST');
$baseDeDatos = getenv('DB_NAME');
$usuario = getenv('DB_USER');
$contrasena = getenv('DB_PASSWORD');
$dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

try {
    $pdo = new PDO($dsn, $usuario, $contrasena, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
    ]);

    $sql = 'SELECT id, nombre, precio, stock FROM productos WHERE id = :id';
    $consulta = $pdo->prepare($sql);
    $consulta->execute(['id' => $id]);
    $producto = $consulta->fetch(PDO::FETCH_ASSOC);
} catch (PDOException $error) {
    error_log($error->getMessage());
    http_response_code(500);
    exit('No se ha podido cargar la ficha.');
}

if ($producto === false) {
    http_response_code(404);
    exit('Producto no encontrado.');
}
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Ficha del producto</title>
</head>
<body>
    <h1><?= $producto['nombre'] ?></h1>
    <p>Identificador: <?= $producto['id'] ?></p>
    <p>Precio: <?= $producto['precio'] ?> €</p>
    <p>Stock: <?= $producto['stock'] ?> unidades</p>
    <p><a href="listado-productos.php">Volver al catálogo</a></p>
</body>
</html>
```

La ficha muestra directamente los campos de los productos de prueba del apartado 2. El precio conserva el formato que devuelve MySQL. Cuando incorporemos nombres recibidos mediante formularios, aplicaremos el escape HTML al mostrarlos.

### Comprueba los resultados

Abre `http://localhost:8080/unidad-05/listado-productos.php`. Pulsa **Ver** en la fila de **Monitor**, comprueba que la ficha muestra sus datos y pulsa **Volver al catálogo**. Para comprobar los errores, puedes modificar el parámetro `id` en la URL de la ficha y observar el estado en la pestaña **Red** del navegador.

| Variante de la URL | Estado | Resultado con los datos iniciales |
| --- | --- | --- |
| `?id=3` | **200** | Ficha de **Monitor**, con precio **129.95 €** y **7** unidades. |
| `?id=999` | **404** | El identificador es válido, pero la consulta no encuentra el producto. |
| `?id=0` | **404** | La consulta no encuentra una fila con ese identificador. |
| `?id=abc` o sin parámetro | **404** | Se muestra el mismo aviso sin consultar MySQL. |

Si falla la conexión o la ejecución del SQL, se devuelve el estado **500**. Consulta el detalle con `docker compose logs apache_php`.

## Practica lo aprendido

Realiza el [ejercicio 3 · Catálogo con ficha y filtro por precio](actividades.md#ejercicio-3-catalogo-con-ficha-y-filtro-por-precio).

## Relación con los criterios de evaluación

| Criterio | Evidencia |
| --- | --- |
| **RA6.c** | Recuperar información mediante una consulta preparada con un identificador recibido por GET. |
| **RA6.d** | Mostrar una ficha con la información que devuelve MySQL. |
| **RA6.e** | Leer una fila como array asociativo y manejar un conjunto de filas en el ejercicio. |

## Referencias

* [Manual de PHP: PDO::prepare](https://www.php.net/manual/es/pdo.prepare.php).
* [Manual de PHP: PDOStatement::bindValue](https://www.php.net/manual/es/pdostatement.bindvalue.php).
* [Manual de PHP: PDOStatement::execute](https://www.php.net/manual/es/pdostatement.execute.php).

## Autoría y licencia

Material elaborado por **Joaquín García** para **Desarrollo Web en Entorno Servidor** de 2.º DAW del **IES Portada Alta**.

Este material se distribuye bajo licencia **Creative Commons Reconocimiento-NoComercial-CompartirIgual (CC BY-NC-SA)**.
