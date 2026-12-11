# 6.2. Ver la ficha de un producto

Partimos del listado del 6.1. Añadiremos un enlace **Ver** por producto y una ficha que recupera una sola fila de MySQL.

## 1. Incluir el identificador y el enlace Ver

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

## 2. Registrar la acción en el punto de entrada

En el `switch` de `index.php`, añade este caso antes de `default`.

```php
case 'ver':
    $controlador->ver();
    break;
```

## 3. Buscar el producto en el modelo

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

## 4. Validar el ID y cargar la ficha

En `controladores/ProductoControlador.php`, añade `ver()`.

```php
    public function ver(): void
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

        require __DIR__ . '/../vistas/ficha-producto.php';
    }
```

## 5. Mostrar los datos en la vista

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

## La ficha paso a paso

**1. Pulsas «Ver» en el listado.** El navegador hace un GET a una URL como `index.php?accion=ver&id=3`. `accion` dice qué quieres hacer e `id` dice sobre qué producto.

**2. `index.php` llama al controlador.** El `switch` entra en `case 'ver'` y ejecuta `$controlador->ver()`. El método lee `id` de la URL y responde con `404` si falta o tiene un valor inválido.

**3. El modelo busca la fila con PDO.** `buscarPorId($id)` ejecuta el `SELECT` preparado. `fetch()` devuelve los datos de ese producto o `false` si el ID válido no existe. En ese segundo caso el controlador también responde con `404`.

**4. La vista recibe `$producto`.** Si hay una fila, el controlador la guarda en esa variable y carga `ficha-producto.php`, que muestra el nombre, el precio y el stock.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.1. Listar productos con un controlador como objeto](06-01-listar-productos-mvc.md) · [Siguiente · 6.3. Filtrar el listado por precio](06-03-filtrar-productos.md)
