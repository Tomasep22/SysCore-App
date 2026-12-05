# SysCore App

Aplicación web con React, TypeScript, Vite y Supabase.

## Requisitos

- Node.js 22 o superior
- pnpm (la versión está fijada en `package.json`)
- Docker Desktop
- Supabase CLI (se instala como dependencia del proyecto)

## Puesta en marcha

1. Clonar el repositorio e instalar dependencias:

   ```bash
   pnpm install
   ```

2. Levantar Supabase local (con Docker Desktop abierto):

   ```bash
   pnpm supabase start
   pnpm supabase status
   ```

3. Crear `.env` y `.env.local` en la raíz, copiando `.env.example` y completando la clave publicable que muestra `pnpm supabase status`:

   ```
   VITE_SUPABASE_URL=http://127.0.0.1:54321
   VITE_SUPABASE_ANON_KEY=<publishable key>
   ```

4. Iniciar el modo desarrollo:

   ```bash
   pnpm dev
   ```

   Abrir `http://localhost:5173`.

## Scripts

| Comando | Descripción |
|---|---|
| `pnpm dev` | Servidor de desarrollo con recarga automática |
| `pnpm build` | Verifica TypeScript y genera la carpeta `dist/` |
| `pnpm lint` | Ejecuta oxlint |
| `pnpm preview` | Sirve el build generado en `dist/` |

## Docker

Para probar la versión de producción en contenedor:

```bash
docker compose up --build
```

Abrir `http://localhost:8080`.

## Despliegue

El proyecto se despliega en Vercel. Cada push a `main` genera un deploy de producción, y cada pull request genera un preview.

Las variables `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` se configuran en Vercel, en *Settings → Environment Variables*, con los valores del proyecto de Supabase en la nube.

## Integración continua

El workflow `.github/workflows/ci.yml` instala dependencias, ejecuta el lint, compila la app y construye la imagen Docker en cada push y pull request.
