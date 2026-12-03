# Juguemos — landing

Sitio estático (un solo `index.html`, sin build). Se publica tal cual en Vercel.

## Probar en local

```bash
npx serve .
```

## Publicar en Vercel

vercel.com → **Add New… → Project** → importá este repo → Framework Preset: **Other**, sin build command → **Deploy**.

## Lista de espera

El formulario guarda cada email en Supabase (proyecto `juguemos`, tabla `public.lista_espera`).

- Desde la web solo se puede **anotar** (RLS + permiso de insert sobre `email`); nadie puede leer la lista con la clave pública.
- Emails duplicados (sin importar mayúsculas) se ignoran; los inválidos se rechazan.
- Para ver quiénes se anotaron: Supabase → Table Editor → `lista_espera`, o en el SQL Editor:
  `select email, created_at from public.lista_espera order by created_at desc;`

## Pendientes

- **Footer:** reemplazar `[EMAIL DE CONTACTO]`, `[TÉRMINOS]` y `[PRIVACIDAD]`. Redes: Instagram @juguemosok, TikTok @juguemos817.
- **Botón "Descargar":** hoy lleva a la lista de espera; cambiarlo por los links de las tiendas cuando la app esté publicada.
