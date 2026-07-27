# Portal de Ingeniería

Centro de Aplicaciones **Polyline SAC**. Portal interno construido con Flask 3 donde los usuarios registran sus propias aplicaciones web (URL + metadatos), las abren desde un panel central (cada apertura se registra en un historial), marcan favoritas y consultan estadísticas de uso. Los administradores pueden ver y gestionar todo el contenido del sistema.

---

## Características

- Registro e inicio de sesión con Flask-Login.
- Alta, edición y baja de aplicaciones con **categoría** y **estado** (`disponible` / `mantenimiento` / `fuera`).
- Panel personal con las apps del usuario y panel global para administradores.
- Historial de accesos (una fila por click en *abrir*).
- Favoritos por usuario (restringidos por `UniqueConstraint`).
- Estadísticas por usuario y agregadas para admin.
- Rol `admin` / `user` con decorador `admin_required` para rutas privilegiadas.

---

## Requisitos

- Python 3.10+
- MySQL 8 (producción) o SQLite (por defecto en desarrollo).
- `pip` para instalar dependencias.

---

## Instalación

```bash
pip install -r requirements.txt
```

Copia `.env.example` a `.env` y ajusta las variables:

```env
SECRET_KEY=cambia-esto-por-una-clave-secreta-larga
DB_HOST=localhost
DB_PORT=3306
DB_NAME=portal_ingenieria
DB_USER=root
DB_PASSWORD=tu_password
# Alternativa (Render):
# DATABASE_URL=mysql+pymysql://user:password@host:3306/dbname
```

Si `DATABASE_URL` está definida, se usa directamente. En caso contrario se cae a SQLite en `instance/portal.db`.

Inicializa la base de datos y crea el usuario administrador por defecto:

```bash
python create_users.py
```

Credenciales por defecto:

- **Correo:** `admin@polyline.com`
- **Contraseña:** `Admin2024*`

---

## Ejecución

Desarrollo:

```bash
python app.py
```

Producción (Gunicorn, coincide con `Procfile` para Render):

```bash
gunicorn app:app
```

---

## Comandos útiles

| Comando | Descripción |
|---|---|
| `python create_users.py` | Inicializa la BD y siembra al admin. |
| `python reset_admin.py` | Restablece la contraseña del admin al valor por defecto. |
| `python debug_login.py` | Diagnostica el login (dump de tabla `users` y verificación de hash). |
| `python TMP_check_routes.py` | Muestra las rutas URL registradas. |

---

## Arquitectura

Aplicación Flask con estructura por *blueprints*. `app.py:create_app()` conecta SQLAlchemy y Flask-Login y registra seis blueprints:

- `auth` — registro e inicio de sesión.
- `dashboard` — vista principal.
- `apps` — CRUD de aplicaciones y ruta `/open` para lanzarlas.
- `profile` — perfil del usuario.
- `stats` — estadísticas.
- `admin` (prefijo `/admin`) — panel administrativo.

`db.create_all()` se ejecuta al arrancar. **No hay framework de migraciones**: los cambios de esquema sobre tablas existentes deben aplicarse manualmente (ver `create_users.py:agregar_columna_rol` como patrón).

### Modelos

- **User** — `UserMixin`; campo `rol` (`admin` | `user`) con helper `is_admin`. Cascada de borrado a `applications`, `history` y `favorites`.
- **Application** — pertenece a un usuario. `categoria` limitada a `CATEGORIAS`; `estado` a `disponible` / `mantenimiento` / `fuera`.
- **History** — log append-only de accesos.
- **Favorite** — join usuario/aplicación con `UniqueConstraint("user_id", "application_id")`.

### Autorización

Control de acceso en dos niveles, definido inline en cada blueprint:

- **Visibilidad** (`dashboard.py`, `stats.py`): admins ven agregados globales; usuarios normales solo sus datos.
- **Mutación** (`apps.py:_get_owned_app_or_404`): admins editan/eliminan cualquier app; usuarios solo las propias. `_get_app` (sin verificación) se usa a propósito en `/open` para permitir abrir cualquier app registrada.
- **Rutas solo admin**: decorador `admin_required` en `routes/admin.py`, encima de `@login_required`.

### Convención de idioma

Los nombres de columnas, campos de formulario y mensajes flash están en **español** (`nombre`, `correo`, `descripcion`, `categoria`, `fecha_acceso`, etc.). Mantén esta convención al añadir campos o mensajes.

---

## Frontend

Plantillas Jinja que extienden `templates/base.html`, con dos *shells* según autenticación. La barra lateral lee `total_apps_global`, inyectado por el *context processor* `inject_globals` en `app.py`. Se usa Bootstrap 5 + Feather Icons + Chart.js desde CDN. Los estilos y scripts propios viven en `static/css/main.css` y `static/js/main.js`.

---

## Notas y limitaciones

- El correo `admin@polyline.com` es el único autorizado para el dominio `@polyline.com` en el registro. Las cuentas admin no se crean por el formulario público; usa `create_users.py`.
- En despliegues MySQL nuevos, si la columna `rol` no existe el login lo detecta (error 1054) y sugiere ejecutar `create_users.py`.
- No hay suite de tests, linter ni formateador configurados.
