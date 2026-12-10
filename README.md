# HUICHENG V6.26 — Portada más clara y repuestos oficiales

Web multipágina de HUICHENG, preparada para abrir en Visual Studio Code y guardar en GitHub.

## Cómo abrirla

1. Descomprime el ZIP completo.
2. En Visual Studio Code, usa **Archivo > Abrir carpeta** y elige la carpeta descomprimida del proyecto.
3. Comprueba que `index.html` esté junto a las carpetas `assets`, `css`, `js` y `pages`.
4. Abre `index.html` con **Live Server** o con un servidor web local.

## Organización

- `index.html`: inicio del sitio.
- `pages/`: secciones secundarias (Nosotros, Soluciones, Marcas, Productos, Global, Contacto y Actualidad).
- `css/`: estilos, incluido `hc619-footer.css` para el pie de página unificado.
- `js/`: scripts e interacciones.
- `assets/`: logos, imágenes y códigos QR de WeChat.
- `.vscode/`: preferencias de edición de código.

## Cambios del pie de página (V6.19)

- Pie de página corporativo uniforme en las ocho páginas.
- Logo blanco integrado en fondo oscuro, sin rectángulo de fondo.
- Correo y ubicación corporativa; número `+86 181 0251 3690` solo como acceso para preparar un SMS (sin botón de llamada o WhatsApp).
- Enlaces funcionales a las secciones existentes.
- Dos códigos QR de WeChat guardados localmente y visibles también en dispositivos móviles.
- Diseño responsive y línea de separación roja.

## Publicar o respaldar en GitHub

Conserva los archivos y carpetas en la misma estructura. Sube **el contenido** de la carpeta del proyecto, no el ZIP sin extraer ni otra carpeta adicional por encima de `index.html`.

## Aviso sobre imágenes y mensajes

Las fotografías de **Productos destacados** se obtienen de `huicheng-global.com` y todavía dependen de su disponibilidad y de Internet. Las fotografías y QR locales están en `assets/`. El enlace de SMS abre la aplicación de mensajes del dispositivo cuando la tenga; no envía mensajes automáticamente. El formulario de contacto conserva el flujo anterior de preparación de correo para su confirmación.

## Historial de cambios V6.22 (superado en V6.25)

- Solo se modificó la portada de `index.html` y se añadió `css/hc622-hero.css`.
- V6.22 utilizaba una fotografía externa de Pexels, sustituida por una imagen local en V6.25. La versión actual NO depende de Pexels para el Hero.
- El material visual es ilustrativo, no evidencia de instalaciones ni operaciones propias de HUICHENG.
- Título: «CONECTAMOS LA INDUSTRIA CON EL MUNDO» y botones «CONOCER NUESTRAS MARCAS» / «EXPLORAR SOLUCIONES».
- La sección principal tiene degradado para lectura, diseño adaptable a pantallas pequeñas y entrada de texto suave.
- El pie de página, Contacto, Nosotros, Soluciones, Productos, Global y demás apartados no se modificaron.

**Imagen actual de portada:** `assets/huicheng-contenedores.webp`, guardada localmente.


## V6.23 — Ficha del producto más completa

La ventana de fotografías de Productos ahora muestra categoría, descripción general,
indicaciones para una consulta comercial y acceso al formulario. Se mantiene el zoom
y el visor de imagen. No se inventaron especificaciones, precios ni existencias.
La imagen de ACCEXURI no se reemplazó: se necesita el archivo original enviado por el encargado.

## Actualización V6.24

Se ha incorporado el puño de manillar proporcionado para la marca ACCEXURI en Inicio, Marcas y Productos. Se conserva el archivo original como referencia fuera del proyecto y se usa una versión recortada solo para su mejor encuadre en el sitio.


## Cambios V6.25

- La portada de Inicio utiliza la composición de contenedores HUICHENG guardada dentro de `assets/`, sin dependencia de Pexels.

## Cambios V6.26

- Aumentamos la claridad y cambiamos el encuadre de la portada para distinguir mejor el nombre HUICHENG en los contenedores, manteniendo el texto, botones y colores.
- En «Nosotros > Del origen a los mercados» sustituimos la fotografía repetida de contenedores por una composición oficial de repuestos ORIJINARU. La fotografía ya está en `assets/orijinaru-products.webp` y corresponde a la imagen publicada en la web oficial: https://huicheng-global.com/wp-content/uploads/2025/12/NUEVA-COMPOSICION-ORIJINARU-1-scaled.png
- No se modificaron los contenidos ni las interacciones de las otras secciones.
- Para actualizar desde V6.25, reemplaza solo `pages/nosotros.html`, `css/hc68-nosotros.css` y `css/hc622-hero.css`. El README también se actualizó.


## Cambios V6.27 — Conectamos productos con mercados

- En `pages/nosotros.html`, actualizamos la sección de operaciones y logística con el título «CONECTAMOS PRODUCTOS CON MERCADOS» y una descripción breve y natural del abastecimiento y la distribución.
- Se utiliza la fotografía auténtica de XURI compartida para esta actualización, guardada como `assets/xuri-logistica-colaboradora.webp`.
- Los estilos de la fotografía están en `css/hc68-nosotros.css`, con encuadre adaptado a escritorio y celular.
- Inicio, Global, Contacto, Marcas, Productos, Soluciones y Actualidad no cambiaron.


### Ajuste V6.28 — Portada
Se mejoró únicamente `css/hc622-hero.css` para evitar el corte vertical y mostrar el nombre HUICHENG de los contenedores. La imagen es local (`assets/huicheng-contenedores.webp`).
