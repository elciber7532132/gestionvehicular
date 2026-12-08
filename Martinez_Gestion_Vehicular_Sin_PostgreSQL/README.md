# Martínez – Gestión Vehicular (sin PostgreSQL)

Sistema web original conservado con frontend, backend, módulos y reglas existentes. Esta versión reemplaza PostgreSQL por archivos JSON y guarda también las suscripciones/alertas de notificaciones en JSON.

## Almacenamiento

- `database.json`: vehículos, mantenimientos, documentos, observaciones, revisiones, ciclos de aceite, configuración e historial.
- `push-data.json`: suscripciones de notificaciones y alertas enviadas.
- En Render, ambos archivos se guardan en el disco persistente montado en `/var/data`.
- No configures `DATABASE_URL`; esta versión ya no utiliza PostgreSQL ni incluye el paquete `pg`.

**Importante:** el disco persistente de Render requiere un servicio de pago y tiene un costo adicional al del servicio web. No uses almacenamiento efímero si necesitas conservar los datos después de reinicios o despliegues.

## Subir a GitHub, Render y Vercel

1. Sube el contenido de esta carpeta a un repositorio GitHub.
2. En Render crea un Blueprint desde el repositorio (o crea un Web Service Node).
3. Si usas Blueprint, revisa `render.yaml`. Render creará el servicio `martinez-gestion-vehicular` y un disco de 1 GB montado en `/var/data`.
4. En las variables de entorno de Render configura:
   - `ADMIN_PASSWORD`: contraseña fuerte para entrar al sistema.
   - `FRONTEND_URL`: URL de Vercel, por ejemplo `https://tu-proyecto.vercel.app`.
   - `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` y `VAPID_SUBJECT`: solo si deseas activar notificaciones push. La app funciona sin estas tres variables.
   - `SESSION_SECRET` se genera automáticamente desde el Blueprint.
5. En `public/config.js`, cambia `window.API_BASE_URL` por la URL real del servicio backend de Render.
6. En Vercel importa el mismo repositorio y publica el proyecto. Usa la raíz del proyecto (la carpeta que contiene `vercel.json`); no necesita comando de compilación.

## Copias de seguridad y migración

- Dentro del sistema, usa la opción de exportar respaldo para descargar un JSON.
- El backend también expone `GET /api/export` (requiere sesión).
- Para restaurar un respaldo en esta versión, inicia sesión y usa el botón **Importar respaldo** del encabezado. Selecciona el JSON exportado anteriormente; el sistema pedirá confirmación porque reemplaza los registros actuales. También está disponible `POST /api/import` con `Content-Type: application/json` y `Authorization: Bearer <token>`.
- Antes de cambiar el backend antiguo, exporta el respaldo desde el sistema que está en producción. El ZIP recibido no contiene un archivo `data/database.json`; sus registros iniciales están definidos en `server.js`. Por eso, los registros reales que solo existan en una base de datos externa deben exportarse desde el sistema antiguo y luego importarse.

## Desarrollo local

Requiere Node.js 20 o superior.

```bash
npm install
npm start
```

La carpeta `data/` se crea automáticamente en local. En producción, `DATA_DIR=/var/data`.
