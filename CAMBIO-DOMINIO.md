# Qué cambiar cuando SGA tenga su dominio .com.ar

Hoy la web está en https://leo8190.github.io/sga/ y queda en **noindex** a propósito, hasta que exista el dominio definitivo.

Cuando SGA registre el dominio (por ejemplo sgaambiental.com.ar) y esté apuntado a GitHub Pages:

1. Agregar un archivo `CNAME` en la raíz con el dominio (ej. `sgaambiental.com.ar`) y cargarlo en Settings → Pages → Custom domain. Activar Enforce HTTPS.
2. Reemplazar `https://leo8190.github.io/sga/` por `https://DOMINIO/` en:
   - `index.html`: canonical, og:url, og:image, twitter:image y todas las URL del JSON-LD (`@id`, `url`, `logo`, `image`).
   - `robots.txt`: línea Sitemap.
   - `sitemap.xml`: `<loc>`.
   - `llms.txt`: links.
3. Cambiar `<meta name="robots" content="noindex, nofollow">` por `index, follow`.
4. Cargar el dominio en el Perfil de Empresa en Google.
