# OpticaDemo Web

Dos demostraciones comerciales independientes y ficticias: `index.html` (landing basada en la estructura y estilos de la demo óptica original, con las siete fotografías ilustrativas generadas con IA reutilizadas de la landing original, conservando sus binarios exactos y sin incluir el logotipo ni datos comerciales del cliente) y `app.html` (gestión de órdenes basada en el flujo de laboratorio: búsqueda, alta, edición, abonos y documento imprimible). El logo existente de `assets/logo.png` se copia en el build. No se utiliza información comercial, clínica, credenciales ni API del cliente. Los datos son volátiles y exclusivamente ficticios. No es un sistema productivo ni una copia del backend.

## Ejecutar localmente

Desde la raíz del repositorio: `cp assets/logo.png web-demo/logo.png` (en PowerShell: `Copy-Item assets/logo.png web-demo/logo.png`). Luego abrir `web-demo/index.html` o ejecutar `python -m http.server 8000 --directory web-demo`.

## Render

Static Site, rama `demo-web`, build: `cp assets/logo.png web-demo/logo.png && test -s web-demo/index.html && test -s web-demo/app.html`, publish directory: `web-demo`. Sin servicios de backend ni bases de datos. No publicar información real de clientes. Noindex en ambas páginas.
