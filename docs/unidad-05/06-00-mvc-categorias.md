# 6.0.0. Primer ejemplo MVC con un listado de categorías

Al abrir `mvc-demo/index.php`, veremos las categorías de la tabla `categorias_mvc` de la base de datos `tienda`. El modelo consulta MySQL, el controlador recoge las filas y la vista las muestra como una lista HTML.

- [Descargar el ejemplo completo con PHP y SQL](recursos-mvc/MVC_Ejemplo_Categorias_UD5.zip)
- [Descargar el esquema MVC en PDF](recursos-mvc/UD5_MVC_Listado_Categorias.pdf)

## 1. Preparar los datos y los ficheros

Coloca `mvc-demo` en `src/unidad-05/`, dentro del proyecto Docker de la unidad. Reutiliza `conexion.php` del ejemplo descargable. Su función `conectar()` devuelve la conexión PDO que ya sabemos preparar.

```text
src/unidad-05/mvc-demo/
├── index.php
├── conexion.php
├── controladores/
│   └── CategoriaControlador.php
├── modelos/
│   └── CategoriaModelo.php
└── vistas/
    └── listado-categorias.php
```

Con Docker en marcha y desde la carpeta que contiene `compose.yaml`, abre MySQL con `docker compose exec db mysql -u tienda_app -p tienda`. Ejecuta `categorias_mvc.sql` si todavía tienes que crear la tabla y cargar los datos de prueba.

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

## 2. Modelo · consultar MySQL

**`modelos/CategoriaModelo.php`** recibe la conexión PDO en el constructor y la guarda en `$this->pdo`. Su método `listar()` ejecuta el `SELECT`. `fetchAll(PDO::FETCH_ASSOC)` reúne las filas que devuelve MySQL y permite acceder al nombre con la clave `nombre`.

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

## 3. Vista · mostrar los nombres

**`vistas/listado-categorias.php`** recibe la variable `$categorias` que prepara el controlador. El `foreach` añade un `<li>` por cada fila.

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

## 4. Controlador · pedir los datos y cargar la vista

**`controladores/CategoriaControlador.php`** recibe un objeto `CategoriaModelo` en el constructor. En su método `listar()`, llama al método del modelo y guarda lo que recibe en `$categorias`. Después, el `require` ejecuta la vista dentro del método. Por eso el `foreach` de la vista puede usar esa variable.

```php
<?php

class CategoriaControlador
{
    private CategoriaModelo $modelo;

    public function __construct(CategoriaModelo $modelo)
    {
        $this->modelo = $modelo;
    }

    public function listar(): void
    {
        $categorias = $this->modelo->listar();

        require __DIR__ . '/../vistas/listado-categorias.php';
    }
}
```

## 5. Punto de entrada · poner en marcha el listado

**`index.php`** carga los ficheros necesarios, crea primero el modelo y después el controlador, y llama al método `listar()` del controlador.

```php
<?php

require_once __DIR__ . '/conexion.php';
require_once __DIR__ . '/modelos/CategoriaModelo.php';
require_once __DIR__ . '/controladores/CategoriaControlador.php';

$modelo = new CategoriaModelo(conectar());
$controlador = new CategoriaControlador($modelo);
$controlador->listar();
```

Abre [el listado de categorías](http://localhost:8080/unidad-05/mvc-demo/index.php). Deberían aparecer **Almacenamiento, Monitores y Periféricos**, en ese orden por el `ORDER BY nombre`.

## El listado paso a paso

```mermaid
sequenceDiagram
    participant N as Navegador
    participant C as Controlador
    participant M as Modelo
    participant BD as MySQL
    participant V as Vista

    N->>C: Solicita index.php
    Note over C: index.php crea el modelo y el controlador, y llama a listar()
    C->>M: Pide los datos con listar()
    M->>BD: Consulta categorias_mvc
    BD-->>M: Devuelve las filas ordenadas
    M-->>C: Devuelve el array
    Note over C: Guarda el array en $categorias
    C->>V: Carga listado-categorias.php con require
    V-->>C: Genera el HTML del listado
    C-->>N: PHP envía la respuesta HTML
```

**1. El navegador pide `index.php`.** El punto de entrada obtiene la conexión con `conectar()`, la pasa a `new CategoriaModelo(...)` y entrega el modelo a `new CategoriaControlador($modelo)`. La línea `$controlador->listar()` pone en marcha el listado.

**2. El controlador pide las categorías al modelo.** Al entrar en `CategoriaControlador::listar()`, la instrucción `$this->modelo->listar()` llama al otro método `listar()`, el de `CategoriaModelo`. El controlador organiza el recorrido y el modelo se ocupa de la consulta.

**3. El modelo obtiene las filas de MySQL.** PDO ejecuta `SELECT nombre FROM categorias_mvc ORDER BY nombre`. `fetchAll()` devuelve las filas y el controlador guarda el resultado en `$categorias`. Ese array se forma con las filas que devuelve la base de datos en cada petición.

**4. El controlador carga la vista y PHP responde.** El `require` abre `listado-categorias.php` dentro de `CategoriaControlador::listar()`. La vista recorre `$categorias` y genera la lista HTML que recibe el navegador.

En el **6.0.1** reutilizaremos este listado para practicar el acceso con usuario y contraseña.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Siguiente · 6.0.1. Acceder al listado de categorías con usuario y contraseña](06-00-01-acceso-privado-categorias.md)
