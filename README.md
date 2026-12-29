# Para ti, una canción

Prototipo web para dedicar canciones en pareja.

## Publicar en GitHub Pages
1. Crea un repositorio y sube `index.html` y `README.md` a la raíz.
2. Ve a Settings > Pages > Deploy from a branch > `main` / `(root)`.
3. Abre la dirección que aparece (`https://usuario.github.io/repositorio/`).

## Buscadores
- **Apple Music:** no necesita clave.
- **YouTube:** en Google Cloud Console activa "YouTube Data API v3", crea una clave de API y restríngela a tu dirección de GitHub Pages. Pégala en "Claves" dentro de la página.
- **Spotify:** en developer.spotify.com/dashboard crea una app, agrega como Redirect URI la dirección exacta de tu página (con la diagonal final) y copia el Client ID. El dueño necesita Premium y debe autorizar el correo de la otra persona en User Management.

No subas claves ni el Client Secret al repositorio. El Client Secret no se usa.

## Límites
- Los datos viven solo en el navegador: no se sincronizan entre dos teléfonos.
- La notificación es simulada.
- El código de sala no es un mecanismo de seguridad real.
