# 2. Recuperar y mostrar información

En el apartado anterior comprobamos que PHP puede conectarse a MySQL. Ahora usaremos esa conexión para mostrar un catálogo. El objetivo es que puedas seguir el recorrido de cada producto desde una fila de la base de datos hasta una fila de la tabla HTML.

## 2.1. Preparar los datos de ejemplo

Abre Docker Desktop. Desde la carpeta donde está tu `compose.yaml`, arranca el proyecto y abre el cliente de MySQL dentro del contenedor `db`.

```powershell
docker compose up -d
docker compose exec db mysql -u tienda_app -p tienda
```

| Parte | Qué hace |
| --- | --- |
| `docker compose exec db` | Ejecuta el comando siguiente dentro del contenedor MySQL. |
| `mysql` | Abre el cliente de consola para enviar instrucciones al servidor MySQL. |
| `-u tienda_app` | Selecciona el usuario de la aplicación. |
| `-p` | Solicita la contraseña. Escribe la configurada para `tienda_app`, que en el ejemplo es `tienda_local`. |
| `tienda` | Selecciona la base de datos creada en el apartado anterior. |

Cuando veas el indicador `mysql>`, pega el SQL siguiente. Ejecútalo al preparar la práctica. Si vuelves a ejecutar el `INSERT` con los mismos identificadores, MySQL avisará de que ya existen.

```sql
CREATE TABLE IF NOT EXISTS productos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    precio DECIMAL(8, 2) NOT NULL,
    stock INT NOT NULL
);

INSERT INTO productos (id, nombre, precio, stock) VALUES
    (1, 'Teclado', 24.90, 12),
    (2, 'Ratón', 15.50, 20),
    (3, 'Monitor', 129.95, 7);

SELECT id, nombre, precio, stock
FROM productos
ORDER BY nombre;
```

- `CREATE TABLE` define las columnas. Cada producto tiene un identificador único (`PRIMARY KEY`) y MySQL puede asignarlo automáticamente en futuras altas (`AUTO_INCREMENT`).
- `VARCHAR(100)` guarda el nombre. `DECIMAL(8, 2)` guarda el precio con dos decimales. `INT` guarda las unidades como número entero. `NOT NULL` exige un valor.
- `INSERT INTO` incorpora las tres filas de prueba. Los identificadores explícitos permiten reconocerlas al revisar el listado.
- `SELECT` indica qué columnas recuperar, `FROM` indica la tabla y `ORDER BY` ordena las filas por nombre.

Comprueba que aparecen **Monitor**, **Ratón** y **Teclado**, en ese orden. Escribe `exit` para volver a PowerShell.

## 2.2. Del array al resultado de la consulta

En la unidad de arrays, podíamos escribir los productos a mano y recorrerlos con `foreach`. Cada elemento tenía claves como `nombre` o `precio`. Ahora PDO construirá un array con esa misma forma a partir del resultado de MySQL.

```php
$consulta = $pdo->query('SELECT id, nombre, precio, stock FROM productos ORDER BY nombre');
$productos = $consulta->fetchAll(PDO::FETCH_ASSOC);
```

| Instrucción | Qué hace |
| --- | --- |
| `$pdo->query(...)` | Envía a MySQL una consulta fija y devuelve un objeto `PDOStatement`, con el que podemos leer el resultado. |
| `fetchAll(PDO::FETCH_ASSOC)` | Recupera todas las filas restantes como un array. Cada fila es otro array y sus claves son los nombres de las columnas. |
| `$producto['nombre']` | Lee el valor de la columna `nombre` de una fila. |

Si quisiéramos leer una sola fila, podríamos usar `fetch(PDO::FETCH_ASSOC)`. Devuelve la siguiente fila o `false` cuando ya no hay ninguna. En el listado usamos `fetchAll()`, que devuelve un array vacío si la consulta se ejecuta correctamente y devuelve cero filas.

La consulta de este ejemplo está escrita completa en el código. En el apartado 3 veremos cómo hacer consultas que reciben un valor del usuario.

## 2.3. Mostrar los productos en el navegador

Crea `src/unidad-05/listado-productos.php`. Para este primer listado repetimos la conexión del apartado 1 y, dentro del mismo `try`, añadimos la consulta.

```php
<?php
declare(strict_types=1);

$host = getenv('DB_HOST');
$baseDeDatos = getenv('DB_NAME');
$usuario = getenv('DB_USER');
$contrasena = getenv('DB_PASSWORD');

$dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

try {
    $pdo = new PDO($dsn, $usuario, $contrasena, [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);

    $sql = 'SELECT id, nombre, precio, stock FROM productos ORDER BY nombre';
    $consulta = $pdo->query($sql);
    $productos = $consulta->fetchAll(PDO::FETCH_ASSOC);
} catch (PDOException $error) {
    error_log($error->getMessage());
    http_response_code(500);
    exit('No se ha podido cargar el catálogo.');
}
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Catálogo de productos</title>
</head>
<body>
<h1>Catálogo de productos</h1>

<?php if ($productos === []): ?>
    <p>El catálogo está vacío.</p>
<?php else: ?>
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
                <td><?= $producto['nombre'] ?></td>
                <td><?= $producto['precio'] ?> €</td>
                <td><?= $producto['stock'] ?></td>
            </tr>
        <?php endforeach; ?>
        </tbody>
    </table>
<?php endif; ?>
</body>
</html>
```

1. **Conectar y consultar.** PHP abre la conexión, ejecuta el `SELECT` y guarda los resultados en `$productos` antes de enviar el HTML. Si falla la conexión o la consulta, registra el detalle en el servidor y `exit()` interrumpe el script.
2. **Comprobar si hay filas.** `$productos === []` comprueba si el array está vacío. En ese caso se muestra un mensaje. Cuando hay filas, se genera la tabla.
3. **Recorrer las filas.** En cada vuelta del `foreach`, `$producto` contiene una fila. Cada vuelta añade un `<tr>` con sus celdas `<td>`.
4. **Mostrar cada campo.** `<?= ... ?>` envía un valor al HTML. Mostramos directamente el nombre y el precio de los productos de prueba. El precio aparece con el punto decimal que devuelve MySQL. `(int)` convierte el stock en un entero antes de mostrarlo.

En este ejemplo el nombre procede de las filas de prueba que hemos insertado. Cuando el catálogo admita nombres introducidos desde un formulario, tendremos que escaparlos al mostrarlos para que el navegador los trate como texto.

Abre `http://localhost:8080/unidad-05/listado-productos.php`. Comprueba que ves tres filas en el mismo orden que en MySQL y que el Monitor aparece con **129.95 €** y **7** unidades. Si el catálogo devuelve un error, consulta `docker compose logs apache_php` desde la carpeta del proyecto.

## Practica lo aprendido

Realiza el [ejercicio 2 · Productos con poco stock](actividades.md#ejercicio-2-productos-con-poco-stock).

## Relación con los criterios de evaluación

| Criterio | Evidencia |
| --- | --- |
| **RA6.c** | Recuperar los productos almacenados mediante una consulta SQL. |
| **RA6.d** | Mostrar los resultados en una página web. |
| **RA6.e** | Almacenar y recorrer el conjunto de filas devuelto por la consulta. |

## Referencias

* [Manual de PHP: PDO::query](https://www.php.net/manual/es/pdo.query.php).
* [Manual de PHP: PDOStatement::fetchAll](https://www.php.net/manual/es/pdostatement.fetchall.php).
* [Manual de PHP: PDOStatement::fetch](https://www.php.net/manual/es/pdostatement.fetch.php).

## Autoría y licencia

Material elaborado por **Joaquín García** para **Desarrollo Web en Entorno Servidor** de 2.º DAW del **IES Portada Alta**.

Este material se distribuye bajo licencia **Creative Commons Reconocimiento-NoComercial-CompartirIgual (CC BY-NC-SA)**.
