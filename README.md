# Aptenia landing page

Sitio estático de aptenia.cl. Netlify publica la raíz del repo, sin paso de build.

- `index.html`: la página (estilos propios y JS inline).
- `assets/site.css`: Tailwind compilado. Si cambias clases en `index.html`, recompila con Tailwind v3 (`npx tailwindcss -i in.css -o assets/site.css --minify`) usando los colores y fuentes de marca.
- Formulario `diagnostico`: Netlify Forms. Activa las notificaciones por correo en Netlify (Forms > Notifications).
- `assets/og-image.png`: imagen para compartir en redes.
