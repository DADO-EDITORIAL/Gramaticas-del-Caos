# Gramáticas del caos — V7 · GitHub Pages

Proyecto estático: publica el contenido de este ZIP en la raíz del repositorio (o en `docs/` si es la fuente configurada en Pages). `index.html`, `.nojekyll` y `sources/` deben quedar al mismo nivel. CSS y JavaScript están dentro de `index.html`; las imágenes, el PDF y el audio son archivos relativos. No necesita npm, Python, PDF.js ni servidor de aplicación. No hay selector de PDF ni enlace para descargar MP3. El audio público no puede protegerse de descargas mediante HTML.

## Libro final

Se incorpora sin modificación el archivo `GRAMÁTICAS DEL CAOS FINAL CON PORTADA.pdf`, con 41 páginas según el propio archivo PDF (las dobles se muestran como una unidad). Se generaron 41 WebP a 1800 px de ancho, o 2400 px para páginas dobles, directamente del PDF final. Se omiten las cinco páginas preliminares que no aparecen en esta edición. El índice y contador corresponden al PDF nuevo, no a la numeración impresa. Se usa `sources/pdf/paginas-v7/` para evitar mezclar imágenes con las de la edición anterior. Si actualizas un repositorio existente, puedes retirar `sources/pdf/paginas/` (la carpeta antigua) después de copiar las nuevas imágenes.

Se mantiene la navegación con Anterior y Siguiente, Lectura en texto y Sonido de páginas (activado por defecto y silenciable), el foco en el H3 al cambiar de página y la animación que respeta movimiento reducido. El texto de la V6 se remapeó a la edición final; el nuevo PDF no contiene texto extraíble y se requiere cotejo editorial del contenido, orden y descripciones. El contenido HTML sigue disponible sin JavaScript.

## Audiolibro

Se utiliza el MP3 original entregado, de 30 min 7 s, cuya decodificación completa fue comprobada. El reproductor se inicializa independientemente del carrusel y no reinicia la fuente al cargar la página. Incluye reproducción/pausa, saltos de 15 segundos, barra de progreso operable por teclado, tiempo transcurrido y total, velocidad, volumen y recuperación de posición cuando el almacenamiento local está disponible. No inicia automáticamente. Si JavaScript no se ejecuta, aparecen los controles nativos del navegador. No se incluyeron marcas de tiempo por capítulo ni sincronización con páginas: no se proporcionaron tiempos de referencia.

## Publicación y pruebas

Copia `index.html` y toda la carpeta `sources/` del ZIP al repositorio. Conserva el video LSC existente, `gramaticas-del-caos-lsc.mp4`, junto al HTML; no se recibió en los archivos de este proyecto. Los videos de YouTube requieren conexión. Publica en la rama configurada y actualiza el navegador con Ctrl+F5. Comprueba que la etiqueta meta version indica 7.0.

Se comprobaron sintaxis de los scripts, rutas locales (excepto el MP4 de LSC), 41 imágenes y decodificación del MP3. En Chromium se probó el HTML en un documento controlado con el MP3 real suministrado por Blob: reproducción/pausa, saltos, progreso, velocidad, volumen, navegación e índice y lectura textual. El navegador del entorno bloqueó navegación directa a archivos y URLs: queda pendiente la comprobación de las peticiones reales de GitHub Pages, persistencia de posición en el sitio publicado y pruebas con lectores de pantalla. La conformidad WCAG AAA no está certificada.
