# 6.0.1. Acceder al listado de categorías con usuario y contraseña

Vamos a convertir el listado del 6.0.0 en una página privada. Al abrir la misma URL, aparece el formulario de acceso. Si las credenciales son correctas, guardamos el ID del usuario en la sesión y volvemos a `index.php`, que entonces muestra las categorías.

[Descargar el ejemplo completo con acceso privado](recursos-mvc/MVC_Categorias_Acceso_Privado_UD5.zip)

## 1. Preparar la cuenta de prueba

Dentro de MySQL, ejecuta `usuarios_catalogo_demo.sql`. El script prepara la misma tabla que se usa en el 6.8 y crea el usuario **`gestion`** con contraseña **`practica-ud5`** si esa cuenta todavía no existe. En la tabla se guarda el hash de la contraseña. Si ya tenías una cuenta `gestion`, usa su contraseña actual.

```sql
USE tienda;

CREATE TABLE IF NOT EXISTS usuarios_catalogo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    clave_hash VARCHAR(255) NOT NULL
);

INSERT INTO usuarios_catalogo (nombre, clave_hash)
SELECT 'gestion', '$2y$10$NQbBHc1.7LcdlEzh9wD.EuGutnCMQDEpiBzHPMdz.Zhi./ybaLpOO'
WHERE NOT EXISTS (
    SELECT 1 FROM usuarios_catalogo WHERE nombre = 'gestion'
);
```

## 2. Añadir el modelo, el controlador y el formulario

Trabaja en la carpeta `src/unidad-05/mvc-demo/` del 6.0.0. Reutiliza el modelo y el controlador de categorías del 6.0.0. En el paso 4 añadiremos el botón de cierre a la vista del listado.

**`modelos/UsuarioModelo.php`** busca el usuario por nombre con una consulta preparada y recupera su ID y su hash.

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

**`controladores/SesionControlador.php`** muestra el formulario en el GET. En el POST lee las credenciales. Si `password_verify()` confirma la contraseña, regenera el identificador de sesión, guarda el ID del usuario en `$_SESSION['usuario_categorias_id']` y redirige con un `303`. Si las credenciales fallan, muestra el formulario con un aviso. El método `cerrar()` quita el ID del usuario de la sesión de categorías y devuelve al navegador a `index.php`.

```php
<?php

class SesionControlador
{
    private UsuarioModelo $modelo;

    public function __construct(UsuarioModelo $modelo)
    {
        $this->modelo = $modelo;
    }

    public function iniciar(): void
    {
        $error = '';

        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            $nombre = trim((string) filter_input(INPUT_POST, 'nombre'));
            $clave = (string) filter_input(INPUT_POST, 'clave');

            $usuario = $this->modelo->buscarPorNombre($nombre);

            if ($usuario !== false && password_verify($clave, $usuario['clave_hash'])) {
                session_regenerate_id(true);
                $_SESSION['usuario_categorias_id'] = (int) $usuario['id'];

                header('Location: index.php', true, 303);
                exit;
            }

            $error = 'Usuario o contraseña incorrectos.';
        }

        require __DIR__ . '/../vistas/iniciar-sesion.php';
    }

    public function cerrar(): void
    {
        unset($_SESSION['usuario_categorias_id']);
        session_regenerate_id(true);

        header('Location: index.php', true, 303);
        exit;
    }
}
```

**`vistas/iniciar-sesion.php`** contiene el formulario y el mensaje de error.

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

## 3. Proteger el listado desde el punto de entrada

Sustituye **`index.php`** por esta versión. `session_start()` recupera la sesión antes de consultar `$_SESSION`. Primero se comprueba si el formulario ha pedido cerrar la sesión mediante POST. Para las demás peticiones, si hay un ID guardado se ejecuta `CategoriaControlador::listar()`. El `return` termina el punto de entrada después de mostrar el listado. Sin un ID, se ejecuta `SesionControlador::iniciar()`.

```php
<?php

session_start();

require_once __DIR__ . '/conexion.php';
require_once __DIR__ . '/modelos/CategoriaModelo.php';
require_once __DIR__ . '/controladores/CategoriaControlador.php';
require_once __DIR__ . '/modelos/UsuarioModelo.php';
require_once __DIR__ . '/controladores/SesionControlador.php';

$pdo = conectar();
$modeloUsuario = new UsuarioModelo($pdo);
$controladorSesion = new SesionControlador($modeloUsuario);

if (($_GET['accion'] ?? '') === 'salir') {
    if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
        header('Allow: POST');
        http_response_code(405);
        exit('Método no permitido.');
    }

    $controladorSesion->cerrar();
}

if (isset($_SESSION['usuario_categorias_id'])) {
    $modeloCategorias = new CategoriaModelo($pdo);
    $controladorCategorias = new CategoriaControlador($modeloCategorias);
    $controladorCategorias->listar();
    return;
}

$controladorSesion->iniciar();
```

## 4. Poner el botón en el listado privado

En **`vistas/listado-categorias.php`**, coloca este formulario justo debajo de `<h1>Categorías</h1>`. Al pulsar el botón, el navegador envía un POST a `index.php?accion=salir`. El controlador cierra la sesión y redirige al punto de entrada, que vuelve a mostrar el formulario de acceso.

```html
<form method="post" action="index.php?accion=salir">
        <button type="submit">Cerrar sesión</button>
    </form>
```

## El acceso privado paso a paso

`index.php` es el punto de entrada. En cada petición, `session_start()` abre o recupera la sesión. Después, PHP decide si debe cerrar la sesión, mostrar el listado de categorías o pedir las credenciales.

**1. Abres la página por primera vez.** El navegador hace un **GET a `index.php`**. Como aún falta `$_SESSION['usuario_categorias_id']`, se llama a `$controladorSesion->iniciar()`. El método ve que la petición es GET y carga `vistas/iniciar-sesion.php`.

**2. Pulsas «Entrar».** El formulario envía el usuario y la contraseña en un **POST al mismo `index.php`**. PHP vuelve a llamar a `iniciar()`. Esta vez, `UsuarioModelo` busca el nombre en MySQL y recupera el ID y el hash de la contraseña. `password_verify()` comprueba si la contraseña escrita corresponde a ese hash. Si coincide, el controlador regenera el identificador de sesión, guarda el ID del usuario en `$_SESSION['usuario_categorias_id']` y responde con una redirección `303`. Si las credenciales fallan, se vuelve a mostrar el formulario con un aviso.

**3. Aparece el listado privado.** El `303` indica al navegador que haga **una nueva petición GET a `index.php`**. Al pulsar «Entrar» se producen dos peticiones. El POST comprueba las credenciales y el GET abre el listado. En este segundo GET, el navegador envía la cookie de sesión y `session_start()` recupera los datos de esa sesión. Ahora `isset($_SESSION['usuario_categorias_id'])` da `true`, se llama a `CategoriaControlador::listar()` y se muestra el listado. Al recargar, PHP vuelve a encontrar el ID y mantienes el acceso.

**4. Pulsas «Cerrar sesión».** El botón envía un **POST a `index.php?accion=salir`**. PHP lee `accion` en `$_GET` porque el parámetro está en la URL. El punto de entrada comprueba esta acción antes de mostrar el listado y llama a `cerrar()`. Ese método elimina `$_SESSION['usuario_categorias_id']` con `unset()`, regenera el identificador de sesión y redirige con un `303`. En el nuevo GET, falta el ID y vuelve a aparecer el formulario.

## 5. Comprobar el acceso y el cierre

Abre [el punto de entrada de categorías](http://localhost:8080/unidad-05/mvc-demo/index.php) en una ventana privada del navegador.

| Prueba | Resultado esperado |
| --- | --- |
| Abre `index.php` por primera vez. | Aparece el formulario. |
| Envía `gestion` con una contraseña incorrecta. | El formulario muestra un aviso y pide las credenciales otra vez. |
| Envía `gestion` con la contraseña correcta. | Se abre la página privada y aparecen Almacenamiento, Monitores y Periféricos. |
| Recarga la página y, después, abre la misma URL en otro navegador sin sesión. | Al recargar se mantiene el listado. En el otro navegador se pide iniciar sesión. |
| Pulsa **Cerrar sesión** y vuelve a abrir `index.php` en la misma ventana. | Se muestra el formulario de acceso. |

En el 6.8 aplicaremos el inicio y cierre de sesión al CRUD de productos.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.0.0. Primer ejemplo MVC con un listado de categorías](06-00-mvc-categorias.md) · [Siguiente · 6.1. Listar productos con un controlador como objeto](06-01-listar-productos-mvc.md)
