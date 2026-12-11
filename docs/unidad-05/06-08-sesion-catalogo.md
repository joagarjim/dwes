# 6.8. Iniciar y cerrar sesión

Ahora el catálogo completo requiere identificación. Al abrir `index.php` sin sesión aparece el formulario. Tras un acceso correcto, el controlador guarda el ID del usuario y `index.php` abre el listado.

## 6.8.1. Preparar una cuenta de prueba

Si ya creaste la cuenta `gestion` en el 6.0.1 y comprobaste que puedes identificarte, pasa al 6.8.2. El catálogo reutiliza esa cuenta y guarda el acceso con su propia clave de sesión.

Desde la carpeta del `compose.yaml`, entra en MySQL. Usa la contraseña de la cuenta `tienda_app` de tu entorno.

```powershell
docker compose exec db mysql -u tienda_app -p tienda
```

En la consola de MySQL, crea la tabla.

```sql
CREATE TABLE IF NOT EXISTS usuarios_catalogo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    clave_hash VARCHAR(255) NOT NULL
);
```

Desde PowerShell, genera el hash de la contraseña de prueba.

```powershell
docker compose exec apache_php php -r "echo password_hash('practica-ud5', PASSWORD_DEFAULT), PHP_EOL;"
```

Copia el resultado completo, incluidos los signos `$`, y pégalo en el `INSERT` dentro de la consola de MySQL.

```sql
INSERT INTO usuarios_catalogo (nombre, clave_hash)
VALUES ('gestion', 'PEGA_AQUÍ_EL_HASH_COMPLETO');
```

Si `gestion` ya existe pero la contraseña falla porque el hash quedó mal copiado, ejecuta esto en PowerShell para generar y guardar el hash directamente.

```powershell
@'
<?php
require '/var/www/html/unidad-05/mvc/conexion.php';

$pdo = conectar();
$hash = password_hash('practica-ud5', PASSWORD_DEFAULT);

$consulta = $pdo->prepare(
    'UPDATE usuarios_catalogo SET clave_hash = :hash WHERE nombre = :nombre'
);
$consulta->execute(['hash' => $hash, 'nombre' => 'gestion']);

echo 'Filas actualizadas: ', $consulta->rowCount(), PHP_EOL;
'@ | docker compose exec -T apache_php php
```

## 6.8.2. Conectar el formulario con la sesión

Crea `modelos/UsuarioModelo.php`.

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

Crea `controladores/SesionControlador.php`. `password_verify()` compara la contraseña del formulario con el hash guardado. Si coincide, se guarda el ID en `$_SESSION` y se vuelve a `index.php`. Si falla, la vista vuelve a mostrar el formulario con un aviso.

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
                $_SESSION['usuario_catalogo_id'] = (int) $usuario['id'];

                header('Location: index.php', true, 303);
                exit;
            }

            $error = 'Usuario o contraseña incorrectos.';
        }

        require __DIR__ . '/../vistas/iniciar-sesion.php';
    }
}
```

Crea `vistas/iniciar-sesion.php`.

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

En `index.php`, sustituye todo el bloque anterior al `switch` por el siguiente. Primero se abre y comprueba la sesión. Después se crean los dos controladores, cada uno con su modelo. Ambos modelos reciben la misma conexión PDO durante la petición.

```php
<?php

session_start();

require_once __DIR__ . '/conexion.php';
require_once __DIR__ . '/modelos/ProductoModelo.php';
require_once __DIR__ . '/controladores/ProductoControlador.php';
require_once __DIR__ . '/modelos/UsuarioModelo.php';
require_once __DIR__ . '/controladores/SesionControlador.php';

$sesionIniciada = isset($_SESSION['usuario_catalogo_id']);
$accion = $_GET['accion'] ?? ($sesionIniciada ? 'listar' : 'entrar');

if (!$sesionIniciada && $accion !== 'entrar') {
    header('Location: index.php', true, 303);
    exit;
}

$pdo = conectar();
$modelo = new ProductoModelo($pdo);
$controlador = new ProductoControlador($modelo);
$modeloUsuario = new UsuarioModelo($pdo);
$controladorSesion = new SesionControlador($modeloUsuario);
```

Añade al `switch` el caso de entrada.

```php
case 'entrar':
    $controladorSesion->iniciar();
    break;
```

Abre `index.php` sin sesión. Introduce primero una contraseña incorrecta y comprueba que vuelve a pedir las credenciales. Después identifica la cuenta de prueba `gestion` con `practica-ud5` o con la contraseña que ya tuviera configurada. Comprueba que se abre el listado.

## 6.8.3. Cerrar sesión

Añade el método `cerrar()` dentro de la clase `SesionControlador`, antes de su última llave.

```php
    public function cerrar(): void
    {
        unset($_SESSION['usuario_catalogo_id']);
        session_regenerate_id(true);

        header('Location: index.php', true, 303);
        exit;
    }
```

Añade en el listado, debajo del título, el botón de cierre. Si al probar el acceso habías colocado un aviso **Sesión iniciada**, sustituye ese bloque por este formulario.

```html
<form method="post" action="index.php?accion=salir">
    <button type="submit">Cerrar sesión</button>
</form>
```

El `index.php` completo queda así. El caso `salir` se ejecuta con el POST del formulario.

```php
<?php

session_start();

require_once __DIR__ . '/conexion.php';
require_once __DIR__ . '/modelos/ProductoModelo.php';
require_once __DIR__ . '/controladores/ProductoControlador.php';
require_once __DIR__ . '/modelos/UsuarioModelo.php';
require_once __DIR__ . '/controladores/SesionControlador.php';

$sesionIniciada = isset($_SESSION['usuario_catalogo_id']);
$accion = $_GET['accion'] ?? ($sesionIniciada ? 'listar' : 'entrar');

if (!$sesionIniciada && $accion !== 'entrar') {
    header('Location: index.php', true, 303);
    exit;
}

$pdo = conectar();
$modelo = new ProductoModelo($pdo);
$controlador = new ProductoControlador($modelo);
$modeloUsuario = new UsuarioModelo($pdo);
$controladorSesion = new SesionControlador($modeloUsuario);

switch ($accion) {
    case 'entrar':
        $controladorSesion->iniciar();
        break;

    case 'listar':
        $controlador->listar();
        break;

    case 'ver':
        $controlador->ver();
        break;

    case 'crear':
        $controlador->crear();
        break;

    case 'modificar':
        $controlador->modificar();
        break;

    case 'eliminar':
        $controlador->eliminar();
        break;

    case 'stock':
        $controlador->stock();
        break;

    case 'salir':
        if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
            header('Allow: POST');
            http_response_code(405);
            exit('Método no permitido.');
        }

        $controladorSesion->cerrar();
        break;

    default:
        http_response_code(404);
        exit('Acción desconocida.');
}
```

## El acceso al catálogo paso a paso

**1. Abres `index.php` sin identificarte.** `session_start()` abre o recupera la sesión. Al faltar `usuario_catalogo_id`, la acción por defecto es `entrar`. Si intentas abrir directamente una ficha o un formulario de edición, la comprobación previa al `switch` te devuelve al inicio de sesión.

**2. Envías el formulario.** El POST vuelve a la acción `entrar`. `SesionControlador::iniciar()` pide a `UsuarioModelo` que busque el usuario con PDO. Si los datos fallan, la vista vuelve a mostrar el formulario y el aviso.

**3. Si las credenciales son correctas, se abre el catálogo.** `password_verify()` verifica la contraseña, el controlador regenera el identificador de sesión y guarda `usuario_catalogo_id`. Después del `303`, el navegador hace otro GET a `index.php`. PHP recupera la sesión y ahora elige `listar` por defecto.

**4. Pulsas «Cerrar sesión».** El formulario envía un POST con `accion=salir` en la URL. El `switch` llama a `SesionControlador::cerrar()`, que elimina el ID de la sesión, regenera su identificador y redirige. En el siguiente GET se muestra otra vez el formulario.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.7. Registrar movimientos de stock](06-07-movimientos-stock.md) · [Siguiente · 6.9. Comprobaciones finales](06-09-comprobaciones-finales.md)
