# Rastreador de Asistencia (optimizado móvil)

**Archivos incluidos**
- `rastreador_asistencia_optimizado.html` — la aplicación principal (HTML + JS, sin dependencias externas).
- `index.html` — página de inicio con enlace a la app (lista para GitHub Pages).
- `README.md` — este archivo.
- `LICENSE` — licencia MIT.
- `package.json` — metadata mínima por si quieres agregar scripts.

## Uso rápido

1. Clona o descarga el repo.
2. Abre `index.html` o `/rastreador_asistencia_optimizado.html` en un navegador (Safari en iPhone recomendado).
3. Para instalar como PWA en iPhone: abrir en Safari → compartir → "Añadir a pantalla de inicio".
4. Para publicar en GitHub Pages: crea un repo nuevo y sube estos archivos. En Settings → Pages, elige la rama `main` (o `gh-pages`) y la carpeta `/` como fuente.

## Personalización
- Cambia las fechas `START` y `END` directamente en el archivo HTML si tu curso tiene otro periodo.
- Las datos se guardan en `localStorage` del navegador; para resetear, usa el botón "Borrar todo" en la app.

