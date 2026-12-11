# 6.7. Registrar movimientos de stock

Desde el catálogo podremos abrir el historial de un producto y registrar una entrada o una salida. El stock y el historial tienen que reflejar la misma operación.

## 1. Enlazar los movimientos y registrar la acción

Añade el enlace **Movimientos de stock** a la columna **Acciones**.

```php
<a href="index.php?accion=stock&amp;id=<?= (int) $producto['id'] ?>">
    Movimientos de stock
</a>
```

Añade el caso al `switch`.

```php
case 'stock':
    $controlador->stock();
    break;
```

## 2. Consultar el historial y registrar el movimiento en el modelo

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

## 3. Validar los datos del movimiento en el controlador

Añade `stock()` a `controladores/ProductoControlador.php`.

```php
    public function stock(): void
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
            $tipo = $_POST['tipo'] ?? '';
            $cantidad = filter_input(INPUT_POST, 'cantidad', FILTER_VALIDATE_INT);

            if (!is_int($cantidad) || $cantidad < 1) {
                $error = 'Escribe una cantidad entera mayor que cero.';
            } elseif ($tipo !== 'entrada' && $tipo !== 'salida') {
                $error = 'Selecciona entrada o salida.';
            } else {
                $variacion = $tipo === 'entrada' ? $cantidad : -$cantidad;

                try {
                    if ($this->modelo->registrarMovimiento($id, $variacion)) {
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

        $movimientos = $this->modelo->listarMovimientos($id);

        require __DIR__ . '/../vistas/movimientos-stock.php';
    }
```

## 4. Mostrar el formulario y el historial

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

## El movimiento de stock paso a paso

**1. Abres «Movimientos de stock».** La URL lleva `accion=stock` y el ID. `index.php` llama a `$controlador->stock()`. En el GET, el controlador pide al modelo los datos del producto y el historial, y carga la vista.

**2. Envías una entrada o una salida.** El formulario envía un POST. El controlador comprueba el tipo y que las unidades sean un entero positivo. Convierte la cantidad en una variación. Por ejemplo, una entrada de tres es `+3` y una salida de dos es `-2`.

**3. El modelo intenta guardar los dos cambios juntos.** Dentro de la transacción, el `UPDATE` suma la variación si hay stock suficiente. Si actualiza la fila, el `INSERT` guarda el movimiento. `commit()` confirma ambos cambios. Si falta stock o falla la operación, `rollBack()` revierte los cambios que se hayan hecho.

**4. Compruebas el resultado en la vista.** Si se guarda, el `303` provoca un nuevo GET y la vista recibe el stock y el historial actualizados. Si se rechaza, el controlador muestra el aviso. Una salida rechazada por stock insuficiente deja el stock y el historial tal como estaban.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.6. Eliminar un producto](06-06-eliminar-producto.md) · [Siguiente · 6.8. Iniciar y cerrar sesión](06-08-sesion-catalogo.md)
