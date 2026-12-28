# Cafetera del turno A

Microapp HTML para Juan Pablo, Moises, Jesus, Alejandro y Daniel. Café a precio fijo de **0,50 €**.

- Acceso individual mediante contraseña.
- Cuentas compartidas entre móviles con Supabase Auth y PostgreSQL.
- Registro de cafés, pagos a la caja, compras con concepto libre y pagos directos a un compañero.
- Saldo a favor cuando una aportación supera la deuda.
- Historial con anulación de movimientos propios.
- Exportación de movimientos en JSON.
- Diseño adaptable al móvil y cierre por inactividad.

## Estado

**En servicio.** La app está publicada en https://credenze.github.io/Cafetera/ y la base de datos de Supabase contiene las cuentas reales de los cinco compañeros. No repitas el alta de usuarios ni ejecutes los SQL de instalación sobre esa base. El proyecto de Supabase también lo usan otros servicios: cualquier migración debe limitarse a los objetos de Cafetera.

GitHub Pages publica la rama `main`: fusionar un cambio en ella lo pone en producción.

| Archivo | Función |
| --- | --- |
| `index.html` | App compartida. |
| `config.js` | Parámetros públicos de conexión. |
| `supabase.sql` | Esquema inicial: tablas, permisos y funciones. |
| `pagos-entre-companeros.sql` | Migración posterior: compras con concepto y pagos directos. |
| `demo.html` | Versión local de prueba que no sincroniza las cuentas. |

Una instalación nueva necesita los dos SQL, en ese orden. Sigue [CONFIGURACION.md](CONFIGURACION.md).

No hay contraseñas ni claves privadas en este repositorio.

## Apuntes sin confirmar

Si se corta la conexión al guardar, la app comprueba si el apunte llegó. Cuando no puede saberlo, avisa y conserva su identificador en la pestaña. Al repetir el mismo apunte envía ese identificador, y la base de datos rechaza el duplicado. La protección se pierde si se cierra la pestaña: en ese caso, mira el historial antes de repetir.
