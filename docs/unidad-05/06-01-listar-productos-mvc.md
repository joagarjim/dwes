# 6.1. Listar productos con un controlador como objeto

En el 6.0.0 mostramos las categorías. Aquí aplicaremos el mismo recorrido al catálogo. Desde la primera prueba, la página consulta la tabla `productos` de MySQL y muestra el **nombre, el precio y el stock** de cada producto.

Trabaja en `src/unidad-05/mvc/`, dentro del proyecto Docker de la unidad. Usaremos la base de datos `tienda` y la tabla `productos` de los apartados anteriores.

```text
src/unidad-05/mvc/
├── index.php
├── conexion.php
├── controladores/
│   └── ProductoControlador.php
├── modelos/
│   └── ProductoModelo.php
└── vistas/
    └── listado-productos.php
```

## 1. Conexión · obtener el objeto PDO

Crea **`conexion.php`** con la función `conectar()` que ya conocemos. A partir de la configuración de Docker, esta función devuelve el objeto PDO que usará el modelo para comunicarse con MySQL.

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

## 2. Modelo · leer los productos con PDO

En **`modelos/ProductoModelo.php`**, el constructor recibe la conexión PDO y la guarda en `$this->pdo`. El método `listar()` ejecuta la consulta con `query()`. La consulta recupera todos los productos y los ordena por nombre. Con `fetchAll(PDO::FETCH_ASSOC)`, cada fila queda disponible con las claves `nombre`, `precio` y `stock`.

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

## 3. Controlador · pedir el listado y cargar la vista

En **`controladores/ProductoControlador.php`**, el constructor recibe el objeto `ProductoModelo` y lo guarda en `$this->modelo`. De este modo, el controlador accede a los datos a través del modelo, que ya tiene la conexión PDO. Al ejecutar `listar()`, el controlador guarda las filas en `$productos` y carga la vista con `require`.

```php
<?php

class ProductoControlador
{
    private ProductoModelo $modelo;

    public function __construct(ProductoModelo $modelo)
    {
        $this->modelo = $modelo;
    }

    public function listar(): void
    {
        $productos = $this->modelo->listar();

        require __DIR__ . '/../vistas/listado-productos.php';
    }
}
```

## 4. Vista · mostrar una fila por producto

En **`vistas/listado-productos.php`**, el `foreach` recorre `$productos`. Cada vuelta genera una fila HTML con los tres campos del producto. La vista puede usar `$productos` porque el controlador la carga con `require` justo después de crear esa variable.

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

## 5. Punto de entrada · ejecutar la acción `listar`

En **`index.php`**, `conectar()` crea la conexión PDO. Esa conexión se entrega a `ProductoModelo`, y el objeto del modelo se entrega a `ProductoControlador`. Después, el `switch` decide qué método ejecutar según el valor de `accion`. Si la URL viene sin ese parámetro, se usa `listar`.

```php
<?php

require_once __DIR__ . '/conexion.php';
require_once __DIR__ . '/modelos/ProductoModelo.php';
require_once __DIR__ . '/controladores/ProductoControlador.php';

$modelo = new ProductoModelo(conectar());
$controlador = new ProductoControlador($modelo);

$accion = $_GET['accion'] ?? 'listar';

switch ($accion) {
    case 'listar':
        $controlador->listar();
        break;

    default:
        http_response_code(404);
        exit('Acción desconocida.');
}
```

Con Docker en marcha, abre el [catálogo de productos](http://localhost:8080/unidad-05/mvc/index.php) y comprueba el resultado.

| URL | Resultado esperado |
| --- | --- |
| `index.php` | Aparece la tabla con los productos ordenados por nombre. |
| `index.php?accion=listar` | Aparece el mismo listado. |
| `index.php?accion=prueba` | Aparece «Acción desconocida» con estado `404`. |

## El listado paso a paso

**1. El navegador pide `index.php`.** PHP ejecuta `conectar()`, crea el modelo con esa conexión y crea el controlador con ese modelo. Así, cada objeto recibe lo que necesita para trabajar.

**2. `index.php` elige la acción.** Con `$_GET['accion'] ?? 'listar'`, una petición a `index.php` toma `listar` como valor inicial. El `switch` entra en `case 'listar'` y llama a `$controlador->listar()`.

**3. El controlador pide los datos.** Dentro de `ProductoControlador::listar()`, la expresión `$this->modelo->listar()` ejecuta el otro método `listar()`, el de `ProductoModelo`. El controlador se queda esperando el resultado de esa llamada.

**4. El modelo consulta MySQL y devuelve las filas.** El modelo usa `$this->pdo` para ejecutar el `SELECT`. `fetchAll()` devuelve el array de filas. De vuelta en el controlador, el resultado queda guardado en la variable local `$productos`.

**5. La vista genera el HTML.** El controlador ejecuta `require` desde su método `listar()`. La vista usa `$productos`, recorre las filas con `foreach` y genera la tabla que recibe el navegador.

En el **6.2** añadiremos una opción al mismo `switch` para abrir la ficha de un producto.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.0.1. Acceder al listado de categorías con usuario y contraseña](06-00-01-acceso-privado-categorias.md) · [Siguiente · 6.2. Ver la ficha de un producto](06-02-ver-producto.md)
