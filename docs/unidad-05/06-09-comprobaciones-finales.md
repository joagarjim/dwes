# 6.9. Comprobaciones finales

| Prueba | Resultado esperado |
| --- | --- |
| Abrir `index.php` sin sesión. | Aparece el formulario de inicio de sesión. |
| Introducir credenciales incorrectas y después correctas. | Primero aparece el aviso. Con las credenciales correctas se abre el listado. |
| Filtrar, abrir una ficha, crear un producto y editarlo. | El filtro y la ficha muestran los datos esperados. El alta y la edición se reflejan en el catálogo. |
| Registrar una entrada y una salida. | Se actualiza el stock y queda un movimiento por cada operación. |
| Intentar una salida superior al stock. | Se muestra un aviso y se conservan el stock y el historial. |
| Cancelar el borrado y después confirmar la baja de un producto sin historial. | Primero se conserva la fila. Al confirmar, desaparece. |
| Copiar la URL de edición de un producto real, cerrar sesión y volver a abrir esa URL. | Se vuelven a pedir las credenciales. |

## Practica lo aprendido

Realiza el [ejercicio 6 · Integrar y comprobar el catálogo MVC](actividades.md#ejercicio-6-integrar-y-comprobar-el-catalogo-mvc).

## Así trabaja el modelo, la vista y el controlador

| Parte | Qué hace en el catálogo |
| --- | --- |
| `index.php` | Es el punto de entrada. Abre la sesión, comprueba el acceso y usa `accion` para llamar al método del controlador correspondiente. |
| Controlador | Lee y valida los datos de la petición, llama al modelo y decide si carga una vista o redirige. |
| Modelo | Ejecuta las consultas y las transacciones mediante PDO y devuelve los datos o el resultado de la operación. |
| Vista | Recibe las variables que prepara el controlador y genera el HTML que ve el navegador. |

Por ejemplo, al pulsar **Ver** en el producto 3, el navegador solicita `index.php?accion=ver&id=3`. Con una sesión iniciada, `index.php` llama a `$controlador->ver()`. El controlador valida el ID y pide al modelo que busque la fila. Después carga `vistas/ficha-producto.php` con los datos del producto y el navegador recibe la ficha en HTML.

## La comprobación final paso a paso

**1. Comprueba la entrada.** Abre una ventana privada y entra en `index.php`. Prueba una contraseña incorrecta y después la correcta. Así verificas tanto el aviso de acceso como la aparición del catálogo.

**2. Sigue un producto por varias pantallas.** Crea un producto, búscalo con el filtro, abre su ficha y edítalo. Anota el ID de la ficha y comprueba que después de editar se mantiene ese ID.

**3. Comprueba los cambios en MySQL a través de la aplicación.** Registra una entrada, una salida y una salida superior al stock. Compara el stock y el historial antes y después de cada operación. Usa otro producto sin movimientos para cancelar y después confirmar un borrado.

**4. Comprueba de nuevo el acceso.** Copia la URL de edición del primer producto, cierra sesión y prueba esa URL. Debe aparecer el inicio de sesión. Si algo falla, revisa en orden la URL y su acción, el método del controlador, la consulta del modelo y las variables de la vista.

[Índice del apartado 6](06-organizacion-pruebas-documentacion.md) · [Anterior · 6.8. Iniciar y cerrar sesión](06-08-sesion-catalogo.md) · [Siguiente · 7. Taquilla de eventos](07-actividad-final.md)
