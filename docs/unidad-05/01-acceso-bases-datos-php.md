# 1. Acceso a bases de datos desde PHP

En la unidad anterior usamos sesiones para recordar, por ejemplo, qué productos había añadido una persona al carrito. Ahora necesitamos guardar datos del catálogo que deban estar disponibles en visitas posteriores y para distintos usuarios, como el nombre, el precio y el stock de un producto. Para ello utilizaremos **MySQL** y accederemos a él desde PHP mediante **PDO**.

Al terminar este apartado podrás explicar el papel de cada pieza, preparar el entorno de trabajo y comprobar una conexión desde PHP a MySQL.

## 1.1. Qué hace cada pieza

**PDO** significa **PHP Data Objects** (*objetos de datos de PHP*). Es la interfaz que usa nuestro código PHP para abrir una conexión, ejecutar consultas SQL y leer los resultados. Al escribir `new PDO(...)`, creamos el objeto que representa la conexión. Para comunicarse con MySQL, PDO utiliza el controlador `pdo_mysql` que instalaremos en el contenedor `apache_php`.

| Pieza | Función en el gestor de productos |
| --- | --- |
| **Navegador** | Solicita una página y muestra la respuesta que recibe. |
| **Apache y PHP** | Apache recibe la petición HTTP y PHP ejecuta el código de la aplicación. |
| **PDO y el controlador `pdo_mysql`** | PDO proporciona la interfaz que usa PHP para trabajar con bases de datos. El controlador `pdo_mysql` permite utilizar esa interfaz con MySQL. |
| **MySQL** | Comprueba las credenciales, ejecuta las instrucciones SQL y almacena los datos del catálogo. |

Por ejemplo, cuando alguien consulta el catálogo, el navegador pide la página a Apache. PHP usa PDO para pedir los productos a MySQL y, con los datos que recibe, genera el HTML que Apache devuelve al navegador. En este apartado comprobaremos el paso previo: **PHP puede abrir una conexión con la base de datos**.

## 1.2. Ampliar el proyecto que ya tienes

Abre en VS Code la carpeta en la que ya están `compose.yaml` y `src`. En el equipo del profesor es `C:\GitHub\dwes-profesor`. Usa la carpeta equivalente en tu equipo.

| Ubicación | Qué hacemos |
| --- | --- |
| `compose.yaml` | Ampliamos el archivo existente para arrancar Apache/PHP y MySQL juntos. |
| `Dockerfile` | Creamos este archivo al lado de `compose.yaml`, con ese nombre exacto y sin extensión. |
| `src/` | Aquí están los ejercicios de las unidades anteriores. |
| `src/unidad-05/comprobar-conexion.php` | Creamos la carpeta `unidad-05` dentro de `src` y guardamos ahí el ejercicio de conexión. |

### Paso 1. Añadir el controlador de MySQL a PHP

Una **imagen** contiene los programas y la configuración necesarios para arrancar un servicio. Un **contenedor** es una instancia de esa imagen que Docker puede arrancar y parar. Hasta ahora arrancábamos Apache y PHP a partir de la imagen `php:8.4-apache`. Para que PHP pueda usar PDO con MySQL, construiremos una imagen a partir de esa misma base y le añadiremos el controlador `pdo_mysql`.

Crea el archivo **`Dockerfile`** en la raíz y escribe:

```dockerfile
FROM php:8.4-apache

RUN docker-php-ext-install pdo_mysql
```

- `FROM` indica la imagen de partida. Ya contiene Apache y PHP.
- `RUN` ejecuta una instrucción mientras se construye la imagen. `docker-php-ext-install` es un comando disponible en esa imagen para instalar extensiones de PHP.
- `pdo_mysql` es el controlador que PHP utiliza cuando escribimos `new PDO(...)` con una dirección que empieza por `mysql:`. El servidor MySQL se ejecuta en su propio contenedor.

### Paso 2. Ampliar el archivo compose.yaml

En el servicio `apache_php`, cambia `image: php:8.4-apache` por `build: .` y añade las variables de conexión. Añade el servicio `db` al mismo nivel que `apache_php`. El archivo completo queda así:

```yaml
services:
  apache_php:
    build: .
    ports:
      - "8080:80"
    volumes:
      - ./src:/var/www/html
    environment:
      DB_HOST: db
      DB_NAME: tienda
      DB_USER: tienda_app
      DB_PASSWORD: tienda_local

  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: tienda
      MYSQL_USER: tienda_app
      MYSQL_PASSWORD: tienda_local
      MYSQL_ROOT_PASSWORD: root_local
    volumes:
      - datos_mysql:/var/lib/mysql

volumes:
  datos_mysql:
```

En YAML la sangría indica a qué bloque pertenece cada línea. Usa espacios y copia los niveles tal como aparecen.

| Línea | Qué significa |
| --- | --- |
| `services:` | Agrupa los servicios que Compose gestionará. En este proyecto son `apache_php` y `db`. |
| `build: .` | El punto indica la carpeta que contiene `compose.yaml`. Compose busca allí el `Dockerfile` y construye la imagen de `apache_php`. |
| `"8080:80"` | El puerto de tu ordenador va a la izquierda y el del contenedor a la derecha. Cuando abres `localhost:8080`, la petición llega al puerto `80` de Apache. |
| `./src:/var/www/html` | Conecta la carpeta `src` de tu proyecto con la carpeta que sirve Apache. Cuando editas un PHP en `src`, puedes ver el cambio al recargar la página. |
| `environment:` en `apache_php` | Pasa al programa PHP la dirección de MySQL, el nombre de la base, el usuario y la contraseña. PHP los leerá con `getenv()`. |
| `image: mysql:8.4` | Indica qué imagen utiliza el servicio `db`. |
| `environment:` en `db` | En el primer arranque con un volumen vacío, MySQL crea la base `tienda` y el usuario `tienda_app`, y establece las contraseñas indicadas. `root` es el administrador y PHP se conecta con `tienda_app`. Las claves del ejemplo son para las prácticas locales. |
| `datos_mysql:/var/lib/mysql` | Guarda los datos de MySQL en el volumen `datos_mysql` declarado al final. Docker conserva esos datos aunque se vuelva a crear el contenedor. Cambiar las variables `MYSQL_*` más tarde no modifica los usuarios o las bases que ya existen. |

### Qué significa cada variable de entorno

El bloque `environment:` entrega al contenedor una lista de nombres y valores. Cada servicio recibe los valores de su propio bloque. En este proyecto, MySQL los usa para preparar la base de datos y PHP los lee para abrir la conexión.

**En `db`, la imagen de MySQL reconoce estas variables:**

| Variable | Valor del ejemplo | Para qué sirve |
| --- | --- | --- |
| `MYSQL_DATABASE` | `tienda` | Crea una base de datos llamada `tienda`. |
| `MYSQL_USER` | `tienda_app` | Crea el usuario de la aplicación y le concede permisos sobre `tienda`. |
| `MYSQL_PASSWORD` | `tienda_local` | Establece la contraseña de `tienda_app`. |
| `MYSQL_ROOT_PASSWORD` | `root_local` | Establece la contraseña de `root`, el administrador de MySQL. |

Estos valores se aplican cuando MySQL inicializa por primera vez un volumen vacío. Si el usuario ya existe, cambiar `MYSQL_PASSWORD` en el YAML deja vigente la contraseña guardada en MySQL.

**En `apache_php`, nuestro código PHP lee estas variables:**

| Variable | Valor del ejemplo | Para qué sirve |
| --- | --- | --- |
| `DB_HOST` | `db` | Indica dónde está MySQL. Es el nombre del servicio dentro de Compose. |
| `DB_NAME` | `tienda` | Indica qué base de datos debe abrir PDO. |
| `DB_USER` | `tienda_app` | Indica con qué usuario se identifica PHP ante MySQL. |
| `DB_PASSWORD` | `tienda_local` | Indica qué contraseña usa PHP para ese usuario. |

Hemos elegido los nombres `DB_*` para este proyecto. Por ejemplo, `getenv('DB_USER')` lee `tienda_app` y el código pasa ese valor a `new PDO(...)`.

En el primer arranque, `MYSQL_USER` le dice a MySQL «crea el usuario `tienda_app`». Cuando abrimos la página, `DB_USER` le dice a PHP «conéctate como `tienda_app`». La misma correspondencia se aplica al nombre de la base y a la contraseña. PHP se conecta con la cuenta de la aplicación, por eso la contraseña de `root` solo se configura en `db`.

### Paso 3. Arrancar y comprobar los servicios

Abre **Docker Desktop** y espera a que el motor esté en marcha. En PowerShell, abre la carpeta de tu proyecto, donde está `compose.yaml`, y ejecuta:

```powershell
docker compose up -d --build
docker compose ps
docker compose exec apache_php php --ri pdo_mysql
```

| Instrucción | Qué hace |
| --- | --- |
| `docker compose up -d --build` | `docker compose` lee la configuración del proyecto. `up` crea o actualiza los contenedores y los arranca. `-d` los deja en segundo plano para que puedas seguir utilizando PowerShell. `--build` construye la imagen de `apache_php` a partir del Dockerfile antes de arrancar. |
| `docker compose ps` | Muestra los contenedores y su estado. Busca `apache_php` y `db`. |
| `docker compose exec apache_php php --ri pdo_mysql` | `exec apache_php` ejecuta un comando dentro del contenedor web. `php --ri pdo_mysql` muestra la información de la extensión instalada. |

El primer arranque de MySQL tarda un poco mientras prepara la base y el usuario. Puedes ver ese proceso con `docker compose logs db`. Cuando termine, abre también un ejercicio de una unidad anterior desde su URL habitual para comprobar que Apache sigue sirviendo el contenido de `src`.

### Las dos conexiones del ejercicio

| Quién se conecta | Dirección | Adónde llega |
| --- | --- | --- |
| El navegador, desde tu ordenador | `localhost:8080` | Apache, dentro de `apache_php`. |
| PHP, desde `apache_php` | `db:3306` | MySQL, dentro de `db`. |

`localhost` hace referencia al lugar donde se ejecuta el programa. En el navegador es tu ordenador. Dentro de PHP sería el propio contenedor `apache_php`. Por eso PHP usa `db`, el nombre con el que Compose identifica al servicio MySQL en la red del proyecto.

## 1.3. Abrir la primera conexión

Guarda este ejemplo guiado en `src/unidad-05/comprobar-conexion.php`.

En PHP, los nombres que empiezan por `$` son variables y `=` guarda un valor en ellas. `try` contiene la operación que puede fallar. Si PDO lanza una excepción, PHP pasa a `catch`. `echo` escribe el mensaje de respuesta y `http_response_code(500)` indica un error del servidor.

```php
<?php
declare(strict_types=1);

$host = getenv('DB_HOST');
$baseDeDatos = getenv('DB_NAME');
$usuario = getenv('DB_USER');
$contrasena = getenv('DB_PASSWORD');

$dsn = "mysql:host={$host};port=3306;dbname={$baseDeDatos};charset=utf8mb4";

try {
    $pdo = new PDO($dsn, $usuario, $contrasena, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);

    echo 'Conexión establecida con la base de datos.';
} catch (PDOException $error) {
    error_log($error->getMessage());
    http_response_code(500);
    echo 'No se ha podido conectar con la base de datos.';
}
```

| Instrucción | Qué hace |
| --- | --- |
| `getenv('DB_HOST')` | Lee el nombre del servicio MySQL de las variables de entorno del contenedor web. |
| `$dsn` | El prefijo `mysql:` indica a PDO que use el controlador `pdo_mysql`. El resto indica el servidor, el puerto, la base de datos y la codificación de la conexión. |
| `new PDO(...)` | Abre la conexión con las credenciales del usuario de la aplicación. El objeto `$pdo` se utilizará para ejecutar consultas en el siguiente apartado. |
| `catch (PDOException $error)` | Si falla la conexión, registra el detalle en el servidor y devuelve al navegador un mensaje breve. |

Abre [http://localhost:8080/unidad-05/comprobar-conexion.php](http://localhost:8080/unidad-05/comprobar-conexion.php). Si todo está configurado, verás **Conexión establecida con la base de datos.**

### El cuarto argumento de `new PDO(...)`

Al crear la conexión, los tres primeros argumentos indican adónde conectarse y qué credenciales usar. El cuarto sirve para elegir **cómo queremos que se comporte PDO**. En este ejemplo configuramos un solo ajuste.

Piensa en el idioma de una aplicación. **Idioma** es el nombre del ajuste y **Español** es el valor que eliges. Si escribieras esa elección como un array en PHP, quedaría así.

```php
['idioma' => 'español']
```

Leemos `=>` como «elige este valor para este ajuste». El bloque de PDO se lee de la misma manera.

```php
[
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
]
```

| Parte | Cómo se lee |
| --- | --- |
| `PDO::ATTR_ERRMODE` | «Quiero configurar cómo me avisa PDO de los errores». Es el nombre del ajuste, como `'idioma'`. |
| `=>` | «Para este ajuste, elijo el valor que viene a continuación». |
| `PDO::ERRMODE_EXCEPTION` | «Quiero que me avise lanzando una excepción». Es el valor elegido, como `'español'`. |

Los nombres `ATTR_ERRMODE` y `ERRMODE_EXCEPTION` son constantes que PHP ya tiene definidas en la clase `PDO`. Escribimos `PDO::` delante para indicar a qué clase pertenecen. Los corchetes agrupan las opciones en un array. La **coma final** es opcional: puedes quitarla y la configuración será la misma.

### Cuándo se usa esa opción

1. **Al crear la conexión**, PHP entrega el array a PDO. En ese momento le estamos diciendo cómo debe avisarnos si más adelante falla una consulta.
2. **Al ejecutar una consulta**, si escribimos por error `productoss` y la tabla se llama `productos`, PDO lanza una excepción. El bloque `catch (PDOException $error)` recibe el objeto de ese fallo concreto. Ahí, `$error->getMessage()` obtiene el texto del error.

El array contiene el ajuste que elegimos. El objeto `$error` contiene los detalles del fallo que ha ocurrido. Si falla la conexión inicial, el propio constructor de PDO lanza una excepción y también podemos recogerla con `catch`.

En el PHP 8.4 de esta práctica, lanzar excepciones es el comportamiento predeterminado. Lo dejamos escrito para que puedas reconocer la opción cuando aparezca en otros ejemplos.

### Cómo se lee el DSN

**DSN** significa **Data Source Name**. En PDO es la cadena de texto que identifica el controlador y configura la conexión. Con los valores del ejercicio, queda así.

```text
mysql:host=db;port=3306;dbname=tienda;charset=utf8mb4
```

| Parte | Qué indica |
| --- | --- |
| `mysql:` | Selecciona el controlador `pdo_mysql`. |
| `host=db` | Identifica el servicio de MySQL en la red de Docker Compose. |
| `port=3306` | Indica el puerto en el que escucha MySQL dentro de esa red. |
| `dbname=tienda` | Selecciona la base de datos `tienda`. |
| `charset=utf8mb4` | Fija la codificación de la conexión para poder intercambiar texto con tildes, eñes y otros caracteres Unicode. |

El usuario y la contraseña se pasan como segundo y tercer argumento de `new PDO(...)`.

| Prefijo del DSN | Extensión de PHP | Base de datos |
| --- | --- | --- |
| `mysql:` | `pdo_mysql` | MySQL o MariaDB |
| `pgsql:` | `pdo_pgsql` | PostgreSQL |
| `sqlite:` | `pdo_sqlite` | SQLite |

Cada controlador define qué datos van después del prefijo. Por ejemplo, `sqlite:/ruta/tienda.sqlite` indica la ruta de un archivo. En la práctica usaremos `mysql:` porque nuestro servidor de base de datos es MySQL.

### Si la conexión falla

Consulta `docker compose logs apache_php` para ver el detalle que ha registrado PHP.

| Mensaje del registro | Qué comprobar |
| --- | --- |
| `could not find driver` | Que PHP tenga cargado `pdo_mysql`. Si has añadido el controlador al Dockerfile, reconstruye el servicio web. |
| `Connection refused` | Que MySQL esté iniciado y listo y que PHP utilice el puerto correcto. |
| `Access denied` | Que el usuario y la contraseña de PHP coincidan con los que tiene MySQL. |
| `Unknown database` | Que `DB_NAME` coincida con el nombre de una base de datos existente. |

## Practica lo aprendido

Realiza el [ejercicio 1 · Comprobar y diagnosticar la conexión](actividades.md#ejercicio-1-comprobar-y-diagnosticar-la-conexion) en la página de actividades de la unidad.

## Relación con los criterios de evaluación

| Criterio | Evidencia en este apartado |
| --- | --- |
| **RA6.a** | Explicar cómo accede PHP a MySQL mediante PDO y qué papel cumple el controlador `pdo_mysql`. |
| **RA6.b** | Crear y comprobar una aplicación PHP que establece una conexión con MySQL. |

## Referencias

* [Manual de PHP: PDO](https://www.php.net/manual/es/book.pdo.php).
* [Manual de PHP: DSN de PDO_MYSQL](https://www.php.net/manual/es/ref.pdo-mysql.connection.php).
* [Documentación de Docker: redes en Compose](https://docs.docker.com/compose/how-tos/networking/).
* [Imágenes oficiales de PHP](https://hub.docker.com/_/php) y [MySQL](https://hub.docker.com/_/mysql).

* [Manual de PHP: gestión de errores en PDO](https://www.php.net/manual/es/pdo.error-handling.php).
* [Manual de PHP: arrays y coma final](https://www.php.net/manual/es/language.types.array.php).

## Autoría y licencia

Material elaborado por **Joaquín García** para el módulo de **Desarrollo Web en Entorno Servidor** de 2.º DAW del **IES Portada Alta**.

Este material se distribuye bajo licencia **Creative Commons Reconocimiento-NoComercial-CompartirIgual (CC BY-NC-SA)**.
