# Landing con vista previa para WhatsApp (Open Graph)

## Cómo usar
1. Sube **todo este folder** a Netlify (recomendado) o GitHub Pages.
2. Cambia en `index.html` el enlace del botón:
   Buscar: https://forms.gle/TU-LIGA-AQUI
   Reemplazar por tu URL real del Form.
3. (Opcional, pero recomendado) Después de desplegar, copia la URL final de tu sitio, por ejemplo:
   https://boda-charlotte-alex.netlify.app
   y comprueba la vista previa pegando ese link en WhatsApp.
   *WhatsApp cachea previews.* Si no se actualiza de inmediato, cambia temporalmente el link (añade `?v=2`).

## Notas técnicas
- `og:image` apunta a `/save-the-date.jpg` (1200x630). Netlify resolverá la ruta absoluta.
- Si tu hosting requiere URL absoluta, edita `og:image` a `https://TU-DOMINIO/save-the-date.jpg`.
- Para forzar refresco de preview en WhatsApp, cambia la query: `?t=timestamp`.
