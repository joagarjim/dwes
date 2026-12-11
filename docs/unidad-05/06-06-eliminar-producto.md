# 6.6. Eliminar un producto

El enlace **Eliminar** abrirá una página de confirmación. El borrado se intentará al pulsar el botón del formulario.

## 1. Enlazar la confirmación y registrar la acción

Añade el enlace **Eliminar** junto a **Editar**.

```php
<a href="index.php?accion=eliminar&amp;id=<?= (int) $producto['id'] ?>">Eliminar</a>
```

Registra este caso en `index.php`.

```php
case 'eliminar':
    $controlador->eliminar();
    break;
```

## 2. Preparar el DELETE en el modelo

Añade `eliminar()` dentro de `ProductoModelo`. `rowCount()` indica cuántas filas se han borrado.

```php
public function eliminar(int $id): bool
{
    $consulta = $this->pdo->prepare('DELETE FROM productos WHERE id = :id');
    $consulta->execute(['id' => $id]);

    return $consulta->rowCount() === 1;
}
```

## 3. Validar y confirmar desde el controlador

Añade `eliminar()` al controlador. El GET muestra la confirmación. Solo el POST intenta borrar la fila. Si la clave foránea de `movimientos_stock` impide la baja, se muestra un aviso y se conserva el producto. Si la fila desaparece antes de completar el borrado, el controlador responde con un `404`.

```php
    public function eliminar(): void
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

        $error = '';

        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            try {
                if (!$this->modelo->eliminar($id)) {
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

## 4. Mostrar la confirmación en una vista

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

## La baja paso a paso

**1. Pulsas «Eliminar» en el listado.** El navegador hace un GET a `index.php?accion=eliminar&id=...`. `index.php` llama al controlador, que valida el ID y busca el producto para mostrar su nombre.

**2. Decides en la página de confirmación.** **Cancelar** abre de nuevo el catálogo con un GET. **Confirmar eliminación** envía un POST a la misma acción y entonces el controlador pide al modelo que ejecute el `DELETE`.

**3. El controlador interpreta el resultado.** Si PDO borra una fila, redirige con un `303` y el producto desaparece del listado. Si la fila desapareció antes del borrado, responde con `404`. Si MySQL impide borrarla por tener movimientos, responde con `409` y vuelve a mostrar la confirmación con un aviso.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.5. Modificar un producto](06-05-modificar-producto.md) · [Siguiente · 6.7. Registrar movimientos de stock](06-07-movimientos-stock.md)
