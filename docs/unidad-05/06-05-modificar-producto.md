# 6.5. Modificar un producto

Partimos del formulario de alta del 6.4 y de `buscarPorId()` del 6.2. Vamos a cargar un producto existente, mostrar sus valores y guardar los cambios en su fila.

## 1. Añadir el enlace Editar y registrar la acción

Junto a **Ver**, añade el enlace **Editar**.

```php
<a href="index.php?accion=modificar&amp;id=<?= (int) $producto['id'] ?>">Editar</a>
```

Añade este caso al `switch` de `index.php`.

```php
case 'modificar':
    $controlador->modificar();
    break;
```

## 2. Preparar el UPDATE en el modelo

Añade `modificar()` dentro de `ProductoModelo`. La cláusula `WHERE id = :id` indica qué fila se actualiza.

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

## 3. Compartir la validación del alta y la edición

Ahora extrae las tres comprobaciones del alta para compartirlas. Añade el método privado `validarDatosProducto()` dentro de `ProductoControlador`.

```php
    private function validarDatosProducto(string $nombre, string $precio, string $stock): array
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

Sustituye el método `crear()` del 6.4 por el siguiente. Así el alta y la edición usan las mismas reglas. `validarDatosProducto()` devuelve los mensajes en `$errores`. Cuando el array está vacío, el stock ya se puede convertir a entero para guardarlo.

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

            $errores = $this->validarDatosProducto($nombre, $precio, $stock);

            if ($errores === []) {
                $this->modelo->crear($nombre, $precio, (int) $stock);

                header('Location: index.php', true, 303);
                exit;
            }
        }

        require __DIR__ . '/../vistas/nuevo-producto.php';
    }
```

## 4. Cargar el producto y gestionar la edición

Añade el método `modificar()` dentro de `ProductoControlador`.

```php
    public function modificar(): void
    {
        $id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

        if (!is_int($id) || $id < 1) {
            http_response_code(404);
            exit('Producto no encontrado.');
        }

        $producto = $this->modelo->buscarPorId($id);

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

            $errores = $this->validarDatosProducto($nombre, $precio, $stock);

            if ($errores === []) {
                $this->modelo->modificar($id, $nombre, $precio, (int) $stock);

                header('Location: index.php', true, 303);
                exit;
            }
        }

        require __DIR__ . '/../vistas/editar-producto.php';
    }
```

## 5. Crear la vista de edición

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

Al guardar, `id` sigue en la URL y se lee con `INPUT_GET`. El nombre, el precio y el stock viajan en el cuerpo de la petición y se leen con `INPUT_POST`. Edita la webcam y prueba primero un stock de `-1`. Comprueba que se muestra el error. Después guarda con stock `8` y confirma que se actualiza el producto con el mismo ID.

## La edición paso a paso

**1. Pulsas «Editar» en un producto.** La URL envía `accion=modificar` y el ID del producto. `index.php` ejecuta `$controlador->modificar()`.

**2. El controlador recupera la fila.** Valida el ID y pide al modelo que busque el producto. Si el ID falta, es inválido o no existe, responde con `404`. En el GET, usa los valores de la fila para rellenar el formulario.

**3. Pulsas «Guardar».** El ID sigue en la URL y los campos editados viajan en el cuerpo del POST. El controlador aplica `validarDatosProducto()`, la misma validación que usa el alta. Si hay errores, conserva los valores enviados y vuelve a mostrar el formulario.

**4. El modelo actualiza la fila del mismo ID.** Con datos correctos, `modificar()` ejecuta el `UPDATE`. El controlador devuelve un `303` y el navegador hace un GET al catálogo, donde aparecen los cambios.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.4. Crear un producto](06-04-crear-producto.md) · [Siguiente · 6.6. Eliminar un producto](06-06-eliminar-producto.md)
