# Juguemos — landing

Sitio estático (un solo `index.html`, sin build). Se sube tal cual a Vercel.

## Probar en local

```bash
npx serve .
```

## Publicar en Vercel

1. Subí esta carpeta a un repositorio de GitHub.
2. En vercel.com → **Add New… → Project** → importá el repo.
3. Framework Preset: **Other**. Sin build command, output directory: `.` (la raíz).
4. Deploy.

## Pendientes

- **Lista de espera:** el formulario muestra la confirmación pero no guarda los emails. Definí `WAITLIST_ENDPOINT` en el `<script>` del final de `index.html` (función de Vercel, Formspree, Supabase, etc.).
- **Footer:** reemplazar `[EMAIL DE CONTACTO]`, `[INSTAGRAM]`, `[TÉRMINOS]` y `[PRIVACIDAD]`.
- **Botón "Descargar":** hoy lleva a la lista de espera; cambiarlo por los links de las tiendas cuando la app esté publicada.
