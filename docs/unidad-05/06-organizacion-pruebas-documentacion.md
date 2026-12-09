# 6. Organización, pruebas y documentación

Empezaremos con un listado de categorías en `src/unidad-05/mvc-demo/` para ver cómo se reparten el trabajo el modelo, la vista y el controlador. A partir del 6.1 reorganizaremos el catálogo de productos en `src/unidad-05/mvc/` y reutilizaremos las tablas `productos` y `movimientos_stock`. Ambos ejemplos usan la conexión Docker de los apartados anteriores. Realiza los pasos en orden y prueba cada operación antes de añadir la siguiente.

## 6.0. Primer ejemplo MVC con un listado de categorías

Vamos a mostrar **Periféricos, Monitores y Almacenamiento** en el navegador. Las categorías se guardan en la tabla `categorias_mvc` de la base de datos `tienda`. El controlador pide los datos, el modelo los lee con PDO y la vista los convierte en una lista HTML.

- [Descargar el esquema MVC en PDF](recursos-mvc/UD5_MVC_Listado_Categorias.pdf)
- [Descargar el ejemplo completo con PHP y SQL](recursos-mvc/MVC_Ejemplo_Categorias_UD5.zip)

### Recorrido de una petición

```mermaid
sequenceDiagram
    participant N as Navegador
    participant C as Controlador
    participant M as Modelo
    participant BD as MySQL
    participant V as Vista

    N->>C: Solicita index.php
    Note over C: index.php carga el controlador
    C->>M: Llama a listar()
    M->>BD: Consulta categorias_mvc
    BD-->>M: Devuelve las filas ordenadas
    M-->>C: Devuelve el array
    Note over C: Guarda el array en $categorias
    C->>V: Carga listado-categorias.php con require
    V-->>C: Genera el HTML del listado
    C-->>N: PHP envía la respuesta HTML
```

| Fichero | Función en el ejemplo |
| --- | --- |
| `index.php` | Recibe la petición y carga el controlador. |
| `conexion.php` | Define `conectar()`, que crea y devuelve la conexión PDO. |
| `controladores/categorias.php` | Pide los datos al modelo, los guarda en `$categorias` y carga la vista. |
| `modelos/CategoriaModelo.php` | Ejecuta el `SELECT` y devuelve el array de filas. |
| `vistas/listado-categorias.php` | Recorre `$categorias` y genera un elemento `<li>` por cada nombre. |

### 1. Comprobar que se carga el controlador

Crea la carpeta `src/unidad-05/mvc-demo/` en el proyecto Docker de la unidad. Esta es la estructura que tendrá al completar el ejemplo.

```text
src/unidad-05/mvc-demo/
├── index.php
├── conexion.php
├── controladores/
│   └── categorias.php
├── modelos/
│   └── CategoriaModelo.php
└── vistas/
    └── listado-categorias.php
```

Crea `index.php`. Este fichero se mantiene igual durante los tres pasos.

```php
<?php
declare(strict_types=1);

require __DIR__ . '/controladores/categorias.php';
```

De momento, escribe este contenido en `controladores/categorias.php`.

```php
<?php

echo 'Estamos en el controlador de categorías.';
```

Desde la carpeta donde está `compose.yaml`, arranca el proyecto.

```bash
docker compose up -d --build
```

Abre [el punto de entrada en el navegador](http://localhost:8080/unidad-05/mvc-demo/index.php). Deberías ver el mensaje del controlador.

`__DIR__` lleva dos guiones bajos a cada lado y devuelve la carpeta del fichero donde aparece. El punto `.` une esa carpeta con la ruta que viene a continuación. Cuando la ruta empieza por `/../`, subimos un nivel desde esa carpeta.

### 2. Mostrar una lista con datos de prueba

Sustituye el mensaje del controlador por este array temporal y carga la vista.

```php
<?php

$categorias = [
    ['nombre' => 'Monitores'],
    ['nombre' => 'Periféricos'],
];

require __DIR__ . '/../vistas/listado-categorias.php';
```

Crea `vistas/listado-categorias.php`. Esta vista también nos servirá cuando los datos vengan de MySQL.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Categorías</title>
</head>
<body>
    <h1>Categorías</h1>
    <ul>
        <?php foreach ($categorias as $categoria): ?>
            <li><?= htmlspecialchars($categoria['nombre'], ENT_QUOTES, 'UTF-8') ?></li>
        <?php endforeach; ?>
    </ul>
</body>
</html>
```

Recarga la página y comprueba que aparecen **Monitores** y **Periféricos**. El `require` ejecuta la vista en el mismo ámbito que el controlador, así que el `foreach` puede leer la variable `$categorias`.

Si el editor subraya la variable en la vista, puedes añadir este comentario al principio del fichero.

```php
<?php
/** @var array<int, array{nombre: string}> $categorias */
?>
```

El comentario indica al editor la forma del array. El controlador sigue siendo quien le asigna el valor.

### 3. Recuperar las categorías desde MySQL

Entra en MySQL desde la carpeta del proyecto con la contraseña configurada en Docker.

```bash
docker compose exec db mysql -u tienda_app -p tienda
```

Ejecuta una vez el contenido de `categorias_mvc.sql`. Si el usuario de la aplicación carece de permiso para crear tablas, ejecuta el SQL con el usuario administrador del entorno.

```sql
USE tienda;

CREATE TABLE categorias_mvc (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL
);

INSERT INTO categorias_mvc (nombre) VALUES
    ('Periféricos'),
    ('Monitores'),
    ('Almacenamiento');
```

**`conexion.php`** reúne los datos de conexión a partir de las variables de entorno de Docker.

```php
<?php
declare(strict_types=1);

function conectar(): PDO
{
    $host = getenv('DB_HOST');
    $baseDeDatos = getenv('DB_NAME');
    $usuario = getenv('DB_USER');
    $contrasena = getenv('DB_PASSWORD');

    $dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

    return new PDO($dsn, $usuario, $contrasena, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);
}
```

**`modelos/CategoriaModelo.php`** recibe la conexión PDO y ejecuta la consulta. `fetchAll(PDO::FETCH_ASSOC)` devuelve las filas como un array en el que podemos usar la clave `nombre`.

```php
<?php
declare(strict_types=1);

class CategoriaModelo
{
    private PDO $pdo;

    public function __construct(PDO $pdo)
    {
        $this->pdo = $pdo;
    }

    public function listar(): array
    {
        $consulta = $this->pdo->query(
            'SELECT nombre FROM categorias_mvc ORDER BY nombre'
        );

        return $consulta->fetchAll(PDO::FETCH_ASSOC);
    }
}
```

**`controladores/categorias.php`** es el fichero que cambiamos por última vez. Sustituye el array temporal por una llamada a `listar()`. `require_once` carga los ficheros que definen la función y la clase una sola vez por petición.

```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/../conexion.php';
require_once __DIR__ . '/../modelos/CategoriaModelo.php';

$modelo = new CategoriaModelo(conectar());
$categorias = $modelo->listar();

require __DIR__ . '/../vistas/listado-categorias.php';
```

Recarga [el listado de categorías](http://localhost:8080/unidad-05/mvc-demo/index.php). Ahora deben aparecer **Almacenamiento, Monitores y Periféricos**, en ese orden por el `ORDER BY nombre`. La vista sigue usando el mismo `foreach`. Ahora recibe las filas que devuelve el modelo.

En el 6.1 aplicaremos este mismo recorrido al catálogo de productos.

## 6.1. El listado entra por `index.php`

Crea la carpeta `mvc/` con esta estructura inicial.

```text
src/unidad-05/mvc/
├── index.php
├── conexion.php
├── controladores/
│   └── productos.php
├── modelos/
│   └── ProductoModelo.php
└── vistas/
    └── listado-productos.php
```

### Primera prueba del punto de entrada

Escribe este `index.php`. Cuando la URL llega sin el parámetro `accion`, se utiliza `listar`.

```php
<?php

require_once __DIR__ . '/controladores/productos.php';

$accion = $_GET['accion'] ?? 'listar';

switch ($accion) {
    case 'listar':
        listarProductos();
        break;

    default:
        http_response_code(404);
        exit('Acción desconocida.');
}
```

Por ahora, pon en `controladores/productos.php` esta función.

```php
<?php

function listarProductos(): void
{
    echo 'Estamos en el controlador de productos.';
}
```

Abre [`index.php`](http://localhost:8080/unidad-05/mvc/index.php) y comprueba que aparece el mensaje. Prueba después `index.php?accion=prueba` y comprueba que obtienes un `404`. `require_once` carga el archivo que define la función y el `switch` decide cuándo llamarla.

### Sustituir el mensaje por el listado de MySQL

**`conexion.php`** reúne la configuración de PDO. El controlador llama a `conectar()` cuando necesita consultar la base de datos.

```php
<?php

function conectar(): PDO
{
    $host = getenv('DB_HOST');
    $baseDeDatos = getenv('DB_NAME');
    $dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

    return new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'), [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);
}
```

**`modelos/ProductoModelo.php`** recibe la conexión PDO en el constructor. Para empezar, `listar()` ejecuta la consulta del catálogo y devuelve todas las filas.

```php
<?php

class ProductoModelo
{
    private PDO $pdo;

    public function __construct(PDO $pdo)
    {
        $this->pdo = $pdo;
    }

    public function listar(): array
    {
        $consulta = $this->pdo->query(
            'SELECT nombre, precio, stock FROM productos ORDER BY nombre'
        );

        return $consulta->fetchAll(PDO::FETCH_ASSOC);
    }
}
```

**`controladores/productos.php`** sustituye el mensaje temporal por la llamada al modelo y carga la vista.

```php
<?php

require_once __DIR__ . '/../conexion.php';
require_once __DIR__ . '/../modelos/ProductoModelo.php';

function listarProductos(): void
{
    $modelo = new ProductoModelo(conectar());
    $productos = $modelo->listar();

    require __DIR__ . '/../vistas/listado-productos.php';
}
```

**`vistas/listado-productos.php`** presenta el resultado. Como el `require` está dentro de `listarProductos()`, la vista puede usar la variable local `$productos`.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Catálogo de productos</title>
</head>
<body>
    <h1>Catálogo de productos</h1>
    <table>
        <caption>Productos de la tienda</caption>
        <thead>
            <tr>
                <th scope="col">Nombre</th>
                <th scope="col">Precio</th>
                <th scope="col">Stock</th>
            </tr>
        </thead>
        <tbody>
        <?php foreach ($productos as $producto): ?>
            <tr>
                <td><?= htmlspecialchars($producto['nombre']) ?></td>
                <td><?= $producto['precio'] ?> €</td>
                <td><?= (int) $producto['stock'] ?></td>
            </tr>
        <?php endforeach; ?>
        </tbody>
    </table>
</body>
</html>
```

Abre de nuevo el catálogo y comprueba que los productos aparecen ordenados por nombre.

## 6.2. Ver la ficha de un producto

En el `SELECT` de `listar()`, recupera también `id`.

```sql
SELECT id, nombre, precio, stock FROM productos ORDER BY nombre
```

En la vista del listado, añade la cabecera **Acciones** y esta celda justo después de la del stock, dentro del `foreach`.

```php
<td>
    <a href="index.php?accion=ver&amp;id=<?= (int) $producto['id'] ?>">Ver</a>
</td>
```

El navegador convierte `&amp;` del HTML en `&`. La URL que pide se parece a `index.php?accion=ver&id=3`. `accion` indica a `index.php` qué operación debe ejecutar. `id` indica al controlador qué producto debe buscar.

En el `switch` de `index.php`, añade este caso antes de `default`.

```php
case 'ver':
    mostrarProducto();
    break;
```

Añade `buscarPorId()` dentro de `ProductoModelo`. El tipo `array|false` significa que puede devolver los datos de una fila como array o `false` si la consulta queda sin resultados.

```php
public function buscarPorId(int $id): array|false
{
    $consulta = $this->pdo->prepare(
        'SELECT id, nombre, precio, stock FROM productos WHERE id = :id'
    );
    $consulta->execute(['id' => $id]);

    return $consulta->fetch(PDO::FETCH_ASSOC);
}
```

En `controladores/productos.php`, añade `mostrarProducto()`.

```php
function mostrarProducto(): void
{
    $id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

    if (!is_int($id) || $id < 1) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $modelo = new ProductoModelo(conectar());
    $producto = $modelo->buscarPorId($id);

    if ($producto === false) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    require __DIR__ . '/../vistas/ficha-producto.php';
}
```

Crea `vistas/ficha-producto.php`.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Ficha del producto</title>
</head>
<body>
    <h1><?= htmlspecialchars($producto['nombre']) ?></h1>
    <p>Precio: <?= $producto['precio'] ?> €</p>
    <p>Stock: <?= (int) $producto['stock'] ?></p>

    <p><a href="index.php">Volver al catálogo</a></p>
</body>
</html>
```

Pulsa **Ver** en dos productos y observa cómo cambia el identificador de la URL. Prueba también `index.php?accion=ver&id=abc` y comprueba que devuelve un `404`.

## 6.3. Filtrar el listado por precio

Sustituye `listar()` en el modelo por esta versión. El parámetro `string $precioMaximo = ''` es opcional. Con una cadena vacía se recupera todo el catálogo. Con un precio se ejecuta la consulta preparada.

```php
public function listar(string $precioMaximo = ''): array
{
    if ($precioMaximo === '') {
        $consulta = $this->pdo->query(
            'SELECT id, nombre, precio, stock FROM productos ORDER BY nombre'
        );
    } else {
        $consulta = $this->pdo->prepare(
            'SELECT id, nombre, precio, stock FROM productos
             WHERE precio < :precio_maximo ORDER BY nombre'
        );
        $consulta->execute(['precio_maximo' => $precioMaximo]);
    }

    return $consulta->fetchAll(PDO::FETCH_ASSOC);
}
```

Sustituye `listarProductos()` en el controlador para que recoja el filtro y se lo pase al modelo.

```php
function listarProductos(): void
{
    $precioMaximo = $_GET['precio_maximo'] ?? '';

    if ($precioMaximo !== '' && filter_var($precioMaximo, FILTER_VALIDATE_FLOAT) === false) {
        http_response_code(400);
        exit('Introduce un precio válido.');
    }

    $modelo = new ProductoModelo(conectar());
    $productos = $modelo->listar($precioMaximo);

    require __DIR__ . '/../vistas/listado-productos.php';
}
```

Añade el formulario debajo del título en `vistas/listado-productos.php`.

```php
<form method="get" action="index.php">
    <label for="precio_maximo">Precio máximo (€)</label>
    <input type="number" step="0.01" id="precio_maximo" name="precio_maximo"
           value="<?= htmlspecialchars($precioMaximo) ?>">
    <button type="submit">Filtrar</button>
    <a href="index.php">Quitar filtro</a>
</form>
```

Al enviar el formulario por GET, el navegador solicita una URL como `index.php?precio_maximo=24.90`. Como la URL viene sin `accion`, entra por `listar`. El filtro compara con `<`. Si un producto cuesta exactamente 24,90 €, queda fuera.

## 6.4. Crear un producto

Coloca un enlace **Nuevo producto** debajo del título del listado.

```html
<p><a href="index.php?accion=crear">Nuevo producto</a></p>
```

Añade al `switch` el caso que dirige ambas peticiones al controlador.

```php
case 'crear':
    crearProducto();
    break;
```

El GET abre un formulario vacío. El POST valida los datos y, si son correctos, llama al `INSERT`. Añade el método al modelo.

```php
public function crear(string $nombre, string $precio, int $stock): void
{
    $consulta = $this->pdo->prepare(
        'INSERT INTO productos (nombre, precio, stock) VALUES (:nombre, :precio, :stock)'
    );
    $consulta->execute([
        'nombre' => $nombre,
        'precio' => $precio,
        'stock' => $stock,
    ]);
}
```

Añade la función al controlador. Estas comprobaciones se trasladarán a una función compartida cuando incorporemos la edición.

```php
function crearProducto(): void
{
    $nombre = '';
    $precio = '';
    $stock = '';
    $errores = [];

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $nombre = trim((string) filter_input(INPUT_POST, 'nombre'));
        $precio = trim((string) filter_input(INPUT_POST, 'precio'));
        $stock = trim((string) filter_input(INPUT_POST, 'stock'));

        if (strlen($nombre) < 3 || strlen($nombre) > 100) {
            $errores['nombre'] = 'Escribe un nombre de entre 3 y 100 caracteres.';
        }

        $precioValidado = filter_var($precio, FILTER_VALIDATE_FLOAT);
        if ($precioValidado === false || abs($precioValidado) > 999999.99) {
            $errores['precio'] = 'Escribe un precio válido de hasta 999 999,99 € en valor absoluto.';
        }

        $stockValidado = filter_var($stock, FILTER_VALIDATE_INT);
        if ($stockValidado === false || $stockValidado < 0 || $stockValidado > 10000) {
            $errores['stock'] = 'Escribe un stock entero entre 0 y 10 000.';
        }

        if ($errores === []) {
            $modelo = new ProductoModelo(conectar());
            $modelo->crear($nombre, $precio, $stockValidado);

            header('Location: index.php', true, 303);
            exit;
        }
    }

    require __DIR__ . '/../vistas/nuevo-producto.php';
}
```

Crea `vistas/nuevo-producto.php`. El `<title>` se muestra en la pestaña y el `<h1>` dentro de la página. Los campos conservan los valores introducidos cuando el controlador vuelve a cargar la vista por un error de validación.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Nuevo producto</title>
</head>
<body>
    <h1>Nuevo producto</h1>
    <form method="post" action="index.php?accion=crear">
        <p>
            <label for="nombre">Nombre</label>
            <input id="nombre" name="nombre" value="<?= htmlspecialchars($nombre) ?>">
            <?= $errores['nombre'] ?? '' ?>
        </p>

        <p>
            <label for="precio">Precio (€)</label>
            <input id="precio" name="precio" type="number" step="0.01"
                   value="<?= htmlspecialchars($precio) ?>">
            <?= $errores['precio'] ?? '' ?>
        </p>

        <p>
            <label for="stock">Stock</label>
            <input id="stock" name="stock" type="number" step="1"
                   value="<?= htmlspecialchars($stock) ?>">
            <?= $errores['stock'] ?? '' ?>
        </p>

        <button type="submit">Guardar</button>
    </form>

    <p><a href="index.php">Volver al catálogo</a></p>
</body>
</html>
```

Prueba con `Webcam`, `29.90` y `-1` de stock. Debe aparecer el error de stock. Corrige el stock a `5` y guarda. La respuesta `303` lleva al navegador al listado mediante una nueva petición GET.

## 6.5. Modificar un producto

Junto a **Ver**, añade el enlace **Editar**.

```php
<a href="index.php?accion=modificar&amp;id=<?= (int) $producto['id'] ?>">Editar</a>
```

Añade el caso al `switch` y el método `modificar()` a `ProductoModelo`.

```php
case 'modificar':
    modificarProducto();
    break;
```

```php
public function modificar(int $id, string $nombre, string $precio, int $stock): void
{
    $consulta = $this->pdo->prepare(
        'UPDATE productos SET nombre = :nombre, precio = :precio, stock = :stock WHERE id = :id'
    );
    $consulta->execute([
        'id' => $id,
        'nombre' => $nombre,
        'precio' => $precio,
        'stock' => $stock,
    ]);
}
```

Ahora extrae las tres comprobaciones del alta para compartirlas. Añade `validarDatosProducto()` a `controladores/productos.php`.

```php
function validarDatosProducto(string $nombre, string $precio, string $stock): array
{
    $errores = [];

    if (strlen($nombre) < 3 || strlen($nombre) > 100) {
        $errores['nombre'] = 'Escribe un nombre de entre 3 y 100 caracteres.';
    }

    $precioValidado = filter_var($precio, FILTER_VALIDATE_FLOAT);
    if ($precioValidado === false || abs($precioValidado) > 999999.99) {
        $errores['precio'] = 'Escribe un precio válido de hasta 999 999,99 € en valor absoluto.';
    }

    $stockValidado = filter_var($stock, FILTER_VALIDATE_INT);
    if ($stockValidado === false || $stockValidado < 0 || $stockValidado > 10000) {
        $errores['stock'] = 'Escribe un stock entero entre 0 y 10 000.';
    }

    return $errores;
}
```

En `crearProducto()`, sustituye los tres bloques de validación por `$errores = validarDatosProducto($nombre, $precio, $stock);`. Cuando el array esté vacío, llama a `$modelo->crear($nombre, $precio, (int) $stock);`. La variable `$stockValidado` queda dentro de la función de validación. Al controlador le basta el array de errores para decidir si puede guardar.

Añade `modificarProducto()` al controlador.

```php
function modificarProducto(): void
{
    $id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

    if (!is_int($id) || $id < 1) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $modelo = new ProductoModelo(conectar());
    $producto = $modelo->buscarPorId($id);

    if ($producto === false) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $nombre = $producto['nombre'];
    $precio = (string) $producto['precio'];
    $stock = (string) $producto['stock'];
    $errores = [];

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $nombre = trim((string) filter_input(INPUT_POST, 'nombre'));
        $precio = trim((string) filter_input(INPUT_POST, 'precio'));
        $stock = trim((string) filter_input(INPUT_POST, 'stock'));

        $errores = validarDatosProducto($nombre, $precio, $stock);

        if ($errores === []) {
            $modelo->modificar($id, $nombre, $precio, (int) $stock);

            header('Location: index.php', true, 303);
            exit;
        }
    }

    require __DIR__ . '/../vistas/editar-producto.php';
}
```

Crea `vistas/editar-producto.php`. Los campos son los mismos que en el alta. Cambian el título y el destino del formulario.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Editar producto</title>
</head>
<body>
    <h1>Editar producto</h1>
    <form method="post" action="index.php?accion=modificar&amp;id=<?= $id ?>">
        <p>
            <label for="nombre">Nombre</label>
            <input id="nombre" name="nombre" value="<?= htmlspecialchars($nombre) ?>">
            <?= $errores['nombre'] ?? '' ?>
        </p>

        <p>
            <label for="precio">Precio (€)</label>
            <input id="precio" name="precio" type="number" step="0.01"
                   value="<?= htmlspecialchars($precio) ?>">
            <?= $errores['precio'] ?? '' ?>
        </p>

        <p>
            <label for="stock">Stock</label>
            <input id="stock" name="stock" type="number" step="1"
                   value="<?= htmlspecialchars($stock) ?>">
            <?= $errores['stock'] ?? '' ?>
        </p>

        <button type="submit">Guardar</button>
    </form>

    <p><a href="index.php">Volver al catálogo</a></p>
</body>
</html>
```

Al guardar, `id` sigue en la URL y se lee con `INPUT_GET`. El nombre, el precio y el stock viajan en el cuerpo de la petición y se leen con `INPUT_POST`. Edita la webcam, cambia su stock a `8` y comprueba que se actualiza la misma fila.

## 6.6. Eliminar un producto

Añade el enlace **Eliminar** junto a **Editar**.

```php
<a href="index.php?accion=eliminar&amp;id=<?= (int) $producto['id'] ?>">Eliminar</a>
```

Registra el caso en `index.php` y añade el `DELETE` al modelo.

```php
case 'eliminar':
    eliminarProducto();
    break;
```

```php
public function eliminar(int $id): bool
{
    $consulta = $this->pdo->prepare('DELETE FROM productos WHERE id = :id');
    $consulta->execute(['id' => $id]);

    return $consulta->rowCount() === 1;
}
```

Añade `eliminarProducto()` al controlador. El GET muestra la confirmación. Solo el POST intenta borrar la fila. Si la clave foránea de `movimientos_stock` impide la baja, se muestra un aviso y se conserva el producto. Si la fila desaparece antes de completar el borrado, el controlador responde con un `404`.

```php
function eliminarProducto(): void
{
    $id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

    if (!is_int($id) || $id < 1) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $modelo = new ProductoModelo(conectar());
    $producto = $modelo->buscarPorId($id);

    if ($producto === false) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $error = '';

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        try {
            if (!$modelo->eliminar($id)) {
                http_response_code(404);
                exit('Producto no encontrado.');
            }

            header('Location: index.php', true, 303);
            exit;
        } catch (PDOException $excepcion) {
            if ((int) ($excepcion->errorInfo[1] ?? 0) !== 1451) {
                throw $excepcion;
            }

            http_response_code(409);
            $error = 'Este producto tiene movimientos de stock y no se puede eliminar.';
        }
    }

    require __DIR__ . '/../vistas/eliminar-producto.php';
}
```

Crea `vistas/eliminar-producto.php`.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Eliminar producto</title>
</head>
<body>
    <h1>Eliminar producto</h1>
    <p>¿Quieres eliminar el producto «<?= htmlspecialchars($producto['nombre']) ?>»?</p>

    <?php if ($error !== ''): ?>
        <p><?= htmlspecialchars($error) ?></p>
    <?php endif; ?>

    <form method="post" action="index.php?accion=eliminar&amp;id=<?= $id ?>">
        <button type="submit">Confirmar eliminación</button>
    </form>

    <p><a href="index.php">Cancelar y volver al catálogo</a></p>
</body>
</html>
```

Prueba primero a cancelar y después a confirmar la eliminación de un producto de prueba sin movimientos.

## 6.7. Registrar movimientos de stock

Añade el enlace **Movimientos de stock** a la columna **Acciones**.

```php
<a href="index.php?accion=stock&amp;id=<?= (int) $producto['id'] ?>">
    Movimientos de stock
</a>
```

Añade el caso al `switch`.

```php
case 'stock':
    gestionarStock();
    break;
```

En `ProductoModelo`, añade estos dos métodos. El GET muestra el stock y el historial. El POST pide una cantidad entera positiva y el controlador le pone el signo según el tipo de movimiento. **Una entrada suma unidades. Una salida solo se registra si hay stock suficiente.** El `UPDATE` y el `INSERT` se ejecutan juntos en la transacción.

```php
public function listarMovimientos(int $id): array
{
    $consulta = $this->pdo->prepare(
        'SELECT fecha, cantidad FROM movimientos_stock WHERE producto_id = :id ORDER BY id DESC'
    );
    $consulta->execute(['id' => $id]);

    return $consulta->fetchAll(PDO::FETCH_ASSOC);
}
```

```php
public function registrarMovimiento(int $id, int $variacion): bool
{
    $stockMinimo = $variacion < 0 ? -$variacion : 0;

    $this->pdo->beginTransaction();

    try {
        $actualizar = $this->pdo->prepare(
            'UPDATE productos SET stock = stock + :variacion
             WHERE id = :id AND stock >= :stock_minimo'
        );
        $actualizar->execute([
            'id' => $id,
            'variacion' => $variacion,
            'stock_minimo' => $stockMinimo,
        ]);

        if ($actualizar->rowCount() === 0) {
            $this->pdo->rollBack();
            return false;
        }

        $registrar = $this->pdo->prepare(
            'INSERT INTO movimientos_stock (producto_id, cantidad) VALUES (:id, :cantidad)'
        );
        $registrar->execute(['id' => $id, 'cantidad' => $variacion]);
        $this->pdo->commit();

        return true;
    } catch (PDOException $excepcion) {
        if ($this->pdo->inTransaction()) {
            $this->pdo->rollBack();
        }

        throw $excepcion;
    }
}
```

Si intentas sacar 5 unidades y quedan 4, el `UPDATE` afecta a cero filas y la salida se rechaza. Si añades 5 unidades, el mínimo es 0 y se suman al stock actual.

Añade `gestionarStock()` a `controladores/productos.php`.

```php
function gestionarStock(): void
{
    $id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

    if (!is_int($id) || $id < 1) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $modelo = new ProductoModelo(conectar());
    $producto = $modelo->buscarPorId($id);

    if ($producto === false) {
        http_response_code(404);
        exit('Producto no encontrado.');
    }

    $error = '';

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $tipo = $_POST['tipo'] ?? '';
        $cantidad = filter_input(INPUT_POST, 'cantidad', FILTER_VALIDATE_INT);

        if (!is_int($cantidad) || $cantidad < 1) {
            $error = 'Escribe una cantidad entera mayor que cero.';
        } elseif ($tipo !== 'entrada' && $tipo !== 'salida') {
            $error = 'Selecciona entrada o salida.';
        } else {
            $variacion = $tipo === 'entrada' ? $cantidad : -$cantidad;

            try {
                if ($modelo->registrarMovimiento($id, $variacion)) {
                    header('Location: index.php?accion=stock&id=' . $id, true, 303);
                    exit;
                }

                $error = 'No se ha podido actualizar el stock. Comprueba las existencias.';
            } catch (PDOException $excepcion) {
                error_log($excepcion->getMessage());
                $error = 'No se ha podido registrar el movimiento.';
            }
        }
    }

    $movimientos = $modelo->listarMovimientos($id);

    require __DIR__ . '/../vistas/movimientos-stock.php';
}
```

Crea el fichero **`vistas/movimientos-stock.php`** con ese nombre exacto. `sprintf('%+d', ...)` muestra el signo de cada movimiento en el historial.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Movimientos de stock</title>
</head>
<body>
    <h1>Movimientos de stock</h1>
<p>Producto: <?= htmlspecialchars($producto['nombre']) ?></p>
<p>Stock actual: <?= (int) $producto['stock'] ?></p>

<?php if ($error !== ''): ?>
    <p><?= htmlspecialchars($error) ?></p>
<?php endif; ?>

<form method="post" action="index.php?accion=stock&amp;id=<?= $id ?>">
    <label for="tipo">Tipo de movimiento</label>
    <select id="tipo" name="tipo">
        <option value="entrada">Entrada (sumar)</option>
        <option value="salida">Salida (restar)</option>
    </select>
    <label for="cantidad">Unidades</label>
    <input id="cantidad" name="cantidad" type="number" min="1" step="1" required>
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
                <td><?= htmlspecialchars($movimiento['fecha']) ?></td>
                <td><?= sprintf('%+d', (int) $movimiento['cantidad']) ?></td>
            </tr>
        <?php endforeach; ?>
        </tbody>
    </table>
<?php endif; ?>
<p><a href="index.php">Volver al catálogo</a></p>
</body>
</html>
```

Con 8 unidades, añade 3 y después quita 2. El catálogo debe quedar en 9, con `+3` y `-2` en el historial. Intenta sacar 10 y comprueba que se conservan las 9 unidades y el historial.

## 6.8. Iniciar y cerrar sesión

Ahora el catálogo completo requiere identificación. Al abrir `index.php` sin sesión aparece el formulario. Tras un acceso correcto, el controlador guarda el ID del usuario y `index.php` abre el listado.

### 6.8.1. Preparar una cuenta de prueba

Desde la carpeta del `compose.yaml`, entra en MySQL. Usa la contraseña de la cuenta `tienda_app` de tu entorno.

```powershell
docker compose exec db mysql -u tienda_app -p tienda
```

En la consola de MySQL, crea la tabla.

```sql
CREATE TABLE IF NOT EXISTS usuarios_catalogo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    clave_hash VARCHAR(255) NOT NULL
);
```

Desde PowerShell, genera el hash de la contraseña de prueba.

```powershell
docker compose exec apache_php php -r "echo password_hash('practica-ud5', PASSWORD_DEFAULT), PHP_EOL;"
```

Copia el resultado completo, incluidos los signos `$`, y pégalo en el `INSERT` dentro de la consola de MySQL.

```sql
INSERT INTO usuarios_catalogo (nombre, clave_hash)
VALUES ('gestion', 'PEGA_AQUÍ_EL_HASH_COMPLETO');
```

Si `gestion` ya existe pero la contraseña falla porque el hash quedó mal copiado, ejecuta esto en PowerShell para generar y guardar el hash directamente.

```powershell
@'
<?php
require '/var/www/html/unidad-05/mvc/conexion.php';

$pdo = conectar();
$hash = password_hash('practica-ud5', PASSWORD_DEFAULT);

$consulta = $pdo->prepare(
    'UPDATE usuarios_catalogo SET clave_hash = :hash WHERE nombre = :nombre'
);
$consulta->execute(['hash' => $hash, 'nombre' => 'gestion']);

echo 'Filas actualizadas: ', $consulta->rowCount(), PHP_EOL;
'@ | docker compose exec -T apache_php php
```

### 6.8.2. Conectar el formulario con la sesión

Crea `modelos/UsuarioModelo.php`.

```php
<?php

class UsuarioModelo
{
    private PDO $pdo;

    public function __construct(PDO $pdo)
    {
        $this->pdo = $pdo;
    }

    public function buscarPorNombre(string $nombre): array|false
    {
        $consulta = $this->pdo->prepare(
            'SELECT id, clave_hash FROM usuarios_catalogo WHERE nombre = :nombre'
        );
        $consulta->execute(['nombre' => $nombre]);

        return $consulta->fetch(PDO::FETCH_ASSOC);
    }
}
```

Crea `controladores/sesion.php`. `password_verify()` compara la contraseña del formulario con el hash guardado. Si coincide, se guarda el ID en `$_SESSION` y se vuelve a `index.php`. Si falla, la vista vuelve a mostrar el formulario con un aviso.

```php
<?php

require_once __DIR__ . '/../conexion.php';
require_once __DIR__ . '/../modelos/UsuarioModelo.php';

function iniciarSesion(): void
{
    $error = '';

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $nombre = trim((string) filter_input(INPUT_POST, 'nombre'));
        $clave = (string) filter_input(INPUT_POST, 'clave');

        $modelo = new UsuarioModelo(conectar());
        $usuario = $modelo->buscarPorNombre($nombre);

        if ($usuario !== false && password_verify($clave, $usuario['clave_hash'])) {
            session_regenerate_id(true);
            $_SESSION['usuario_catalogo_id'] = (int) $usuario['id'];

            header('Location: index.php', true, 303);
            exit;
        }

        $error = 'Usuario o contraseña incorrectos.';
    }

    require __DIR__ . '/../vistas/iniciar-sesion.php';
}
```

Crea `vistas/iniciar-sesion.php`.

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Iniciar sesión</title>
</head>
<body>
    <h1>Iniciar sesión</h1>
    <?php if ($error !== ''): ?>
        <p><?= htmlspecialchars($error) ?></p>
    <?php endif; ?>

    <form method="post" action="index.php">
        <p>
            <label for="nombre">Usuario</label>
            <input id="nombre" name="nombre" autocomplete="username" required>
        </p>

        <p>
            <label for="clave">Contraseña</label>
            <input id="clave" name="clave" type="password"
                   autocomplete="current-password" required>
        </p>

        <button type="submit">Entrar</button>
    </form>
</body>
</html>
```

En `index.php`, pon `session_start();` antes de los `require_once` y añade el `require_once` de `controladores/sesion.php`. Cambia la lectura de `accion` y añade la comprobación de sesión antes del `switch`.

```php
$sesionIniciada = isset($_SESSION['usuario_catalogo_id']);
$accion = $_GET['accion'] ?? ($sesionIniciada ? 'listar' : 'entrar');

if (!$sesionIniciada && $accion !== 'entrar') {
    header('Location: index.php', true, 303);
    exit;
}
```

Añade al `switch` el caso de entrada.

```php
case 'entrar':
    iniciarSesion();
    break;
```

Abre `index.php` sin sesión. Introduce primero una contraseña incorrecta y comprueba que vuelve a pedir las credenciales. Después usa `gestion` y `practica-ud5` y comprueba que se abre el listado.

### 6.8.3. Cerrar sesión

Añade `cerrarSesion()` al final de `controladores/sesion.php`.

```php
function cerrarSesion(): void
{
    unset($_SESSION['usuario_catalogo_id']);
    session_regenerate_id(true);

    header('Location: index.php', true, 303);
    exit;
}
```

Añade en el listado, debajo del título, el botón de cierre. Si al probar el acceso habías colocado un aviso **Sesión iniciada**, sustituye ese bloque por este formulario.

```html
<form method="post" action="index.php?accion=salir">
    <button type="submit">Cerrar sesión</button>
</form>
```

El `index.php` completo queda así. El caso `salir` se ejecuta con el POST del formulario.

```php
<?php

session_start();

require_once __DIR__ . '/controladores/productos.php';
require_once __DIR__ . '/controladores/sesion.php';

$sesionIniciada = isset($_SESSION['usuario_catalogo_id']);
$accion = $_GET['accion'] ?? ($sesionIniciada ? 'listar' : 'entrar');

if (!$sesionIniciada && $accion !== 'entrar') {
    header('Location: index.php', true, 303);
    exit;
}

switch ($accion) {
    case 'entrar':
        iniciarSesion();
        break;

    case 'listar':
        listarProductos();
        break;

    case 'ver':
        mostrarProducto();
        break;

    case 'crear':
        crearProducto();
        break;

    case 'modificar':
        modificarProducto();
        break;

    case 'eliminar':
        eliminarProducto();
        break;

    case 'stock':
        gestionarStock();
        break;

    case 'salir':
        if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
            header('Allow: POST');
            http_response_code(405);
            exit('Método no permitido.');
        }

        cerrarSesion();
        break;

    default:
        http_response_code(404);
        exit('Acción desconocida.');
}
```

## 6.9. Comprobaciones finales

| Prueba | Resultado esperado |
| --- | --- |
| Abrir `index.php` sin sesión. | Aparece el formulario de inicio de sesión. |
| Introducir credenciales incorrectas y después correctas. | Primero aparece el aviso. Con las credenciales correctas se abre el listado. |
| Filtrar, abrir una ficha, crear un producto y editarlo. | El filtro y la ficha muestran los datos esperados. El alta y la edición se reflejan en el catálogo. |
| Registrar una entrada y una salida. | Se actualiza el stock y queda un movimiento por cada operación. |
| Intentar una salida superior al stock. | Se muestra un aviso y se conservan el stock y el historial. |
| Cancelar el borrado y después confirmar la baja de un producto sin historial. | Primero se conserva la fila. Al confirmar, desaparece. |
| Cerrar sesión y abrir directamente `index.php?accion=modificar&id=3`. | Se vuelven a pedir las credenciales. |

### Practica lo aprendido

Realiza el [ejercicio 6 · Integrar y comprobar el catálogo MVC](actividades.md#ejercicio-6-integrar-y-comprobar-el-catalogo-mvc).

### Así trabaja el modelo, la vista y el controlador

| Parte | Qué hace en el catálogo |
| --- | --- |
| `index.php` | Es el punto de entrada. Abre la sesión, comprueba el acceso y usa `accion` para llamar al controlador correspondiente. |
| Controlador | Lee y valida los datos de la petición, llama al modelo y decide si carga una vista o redirige. |
| Modelo | Ejecuta las consultas y las transacciones mediante PDO y devuelve los datos o el resultado de la operación. |
| Vista | Recibe las variables que prepara el controlador y genera el HTML que ve el navegador. |

Por ejemplo, al pulsar **Ver** en el producto 3, el navegador solicita `index.php?accion=ver&id=3`. Con una sesión iniciada, `index.php` llama a `mostrarProducto()`. El controlador valida el ID y pide al modelo que busque la fila. Después carga `vistas/ficha-producto.php` con los datos del producto y el navegador recibe la ficha en HTML.
