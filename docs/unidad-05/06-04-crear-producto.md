# 6.4. Crear un producto

Añadiremos un formulario para guardar un producto nuevo. La misma acción `crear` sirve tanto para abrir el formulario como para recibirlo.

## 1. Enlazar el formulario y registrar la acción

Coloca un enlace **Nuevo producto** debajo del título del listado.

```html
<p><a href="index.php?accion=crear">Nuevo producto</a></p>
```

Añade al `switch` el caso que dirige ambas peticiones al controlador.

```php
case 'crear':
    $controlador->crear();
    break;
```

## 2. Preparar el INSERT en el modelo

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

## 3. Leer y validar los datos en el controlador

Añade el método `crear()` dentro de `ProductoControlador`. En el 6.5 extraeremos las comprobaciones a un método privado que compartirán el alta y la edición.

```php
    public function crear(): void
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
                $this->modelo->crear($nombre, $precio, $stockValidado);

                header('Location: index.php', true, 303);
                exit;
            }
        }

        require __DIR__ . '/../vistas/nuevo-producto.php';
    }
```

## 4. Crear la vista del formulario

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

## El alta paso a paso

**1. Pulsas «Nuevo producto».** El navegador hace un GET a `index.php?accion=crear`. El `switch` llama a `$controlador->crear()`, que prepara los campos vacíos y carga `nuevo-producto.php`.

**2. Rellenas el formulario y pulsas «Guardar».** El navegador envía un POST a la misma URL. Sigue entrando en `crear()`, pero ahora el método lee los datos del formulario y los valida.

**3. Si hay errores, vuelves al formulario.** El controlador carga la vista con los valores introducidos y con `$errores`. El ejemplo del stock `-1` permite comprobar este recorrido.

**4. Si los datos son correctos, el modelo hace el `INSERT`.** El controlador llama a `ProductoModelo::crear()`, que guarda la fila mediante PDO. Después responde con un `303`. El navegador hace un nuevo GET a `index.php` y el listado muestra el producto guardado.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.3. Filtrar el listado por precio](06-03-filtrar-productos.md) · [Siguiente · 6.5. Modificar un producto](06-05-modificar-producto.md)
