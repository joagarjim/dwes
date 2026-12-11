# 6.3. Filtrar el listado por precio

La acción `listar` también aceptará un precio máximo. Seguimos usando la misma tabla HTML y el mismo caso del `switch`.

## 1. Adaptar la consulta del modelo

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

## 2. Leer y validar el filtro en el controlador

Sustituye `listar()` en el controlador para que recoja el filtro y se lo pase al modelo.

```php
    public function listar(): void
    {
        $precioMaximo = $_GET['precio_maximo'] ?? '';

        if ($precioMaximo !== '' && filter_var($precioMaximo, FILTER_VALIDATE_FLOAT) === false) {
            http_response_code(400);
            exit('Introduce un precio válido.');
        }

        $productos = $this->modelo->listar($precioMaximo);

        require __DIR__ . '/../vistas/listado-productos.php';
    }
```

## 3. Añadir el formulario a la vista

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

Al enviar el formulario por GET, el navegador solicita una URL como `index.php?precio_maximo=24.90`. Como la URL viene sin `accion`, entra por `listar`. El filtro compara con `<`. Si un producto cuesta exactamente 24,90 €, queda fuera. Prueba después **Quitar filtro** y comprueba que vuelven a aparecer todos los productos.

## El filtro paso a paso

**1. Escribes un precio máximo y pulsas «Filtrar».** El formulario envía un GET como `index.php?precio_maximo=24.90`.

**2. `index.php` usa la acción `listar`.** Como el formulario no envía `accion`, se ejecuta `$controlador->listar()`. El controlador valida el precio si hay un valor. Si el valor es incorrecto, responde con `400`. Si está vacío, le pasa una cadena vacía al modelo.

**3. El modelo elige el `SELECT`.** Con un precio vacío, recupera todos los productos. Si recibe un precio, ejecuta la consulta con `WHERE precio < :precio_maximo`. Un producto que cuesta justo lo indicado queda fuera.

**4. La misma vista muestra el resultado.** El controlador pasa a la vista tanto `$productos` como `$precioMaximo`. El primero llena la tabla y el segundo conserva el valor visible en el formulario. **Quitar filtro** vuelve a pedir `index.php` sin parámetros.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.2. Ver la ficha de un producto](06-02-ver-producto.md) · [Siguiente · 6.4. Crear un producto](06-04-crear-producto.md)
