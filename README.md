# EcoSmart Carmen

Aplicación web en Python para registrar equipos eléctricos, lecturas, alertas y consumo del hogar.

## Mapa del código

- `EcoSmart_Carmen_interfaz.html`: estructura, estilos y JavaScript del navegador. Las solicitudes usan rutas `/api/*`.
- `server.py`: servidor HTTP, autenticación, reglas de consumo, integración opcional con OpenAI y acceso a datos.
- `supabase/schema.sql`: tablas PostgreSQL de cuentas, hogares, equipos, lecturas, alertas y sesiones.
- `render.yaml`: servicio web, comandos de instalación y variables que se configuran en Render.
- `requirements.txt`: dependencias externas de Python.

El recorrido de registro es: formulario HTML → `POST /api/register` → creación de cuenta y hogar → sesión en cookie → carga de `/api/dashboard`.

## Ejecutar localmente

Requiere Python 3.10 o posterior.

```powershell
python server.py
```

Abre http://localhost:8000. Sin `DATABASE_URL`, la aplicación crea `ecosmart.db` local automáticamente. Para usar PostgreSQL localmente, instala `requirements.txt` y configura `DATABASE_URL` en un archivo `.env` basado en `.env.example`.

La integración de sugerencias y chat con OpenAI es opcional. Configura `OPENAI_API_KEY`; el modelo por defecto es `gpt-4o-mini`.

## Preparar Supabase

1. Crea un proyecto Supabase.
2. En **SQL Editor**, abre y ejecuta todo el archivo [supabase/schema.sql](supabase/schema.sql).
3. En **Connect**, copia una cadena PostgreSQL del pooler de sesión (puerto 5432) y guárdala para Render como `DATABASE_URL`. Incluye SSL, por ejemplo `?sslmode=require`. Conserva la contraseña en secreto.
4. No uses la clave `service_role` en el navegador. La aplicación usa PostgreSQL desde el servidor; el esquema habilita RLS y no crea políticas para la API pública.

La base local `ecosmart.db` no se migra automáticamente. La base de Supabase comenzará vacía; las cuentas y lecturas se crean allí cuando se registren usuarios después del despliegue.

## Desplegar en Render

1. Sube este repositorio a GitHub.
2. En Render, selecciona **New > Blueprint** y conecta el repositorio. Render leerá [render.yaml](render.yaml).
3. Añade el valor secreto de `DATABASE_URL` en las variables del servicio. Añade `OPENAI_API_KEY` solo si deseas habilitar las funciones de IA.
4. Despliega y confirma que `/health` responda correctamente.

Render inicia el servidor con `python server.py`, instala `requirements.txt` y usa `/health` para la comprobación de disponibilidad. La cookie de sesión se marca como segura cuando la aplicación corre en Render.

## Subir a Git

Antes de publicar, confirma que `.env` y las bases locales no estén incluidas. `ecosmart.db` estuvo versionada anteriormente; quítala del índice de Git (conservando el archivo local) antes del primer push:

```powershell
git rm --cached ecosmart.db
git add .gitignore .env.example README.md render.yaml requirements.txt server.py EcoSmart_Carmen_interfaz.html supabase/schema.sql
git status
git commit -m "Prepare Supabase and Render deployment"
git push
```

Si la base local contiene información privada, evita subirla al historial del repositorio. No pongas contraseñas de Supabase ni claves API en archivos versionados.

## Ingesta de mediciones

El endpoint de ingesta acepta JSON con `voltage_v`, `current_a`, `power_w` y `energy_kwh`. Envía la clave del equipo como `Authorization: Bearer <device_key>`.
