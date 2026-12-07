# HUICHENG V6.19 — Proyecto corporativo organizado

Web multipágina de HUICHENG, preparada para abrir en Visual Studio Code y guardar en GitHub.

## Cómo abrirla

1. Descomprime el ZIP completo.
2. En Visual Studio Code, usa **Archivo > Abrir carpeta** y elige `HUICHENG_V6_19_PIE_DE_PAGINA_CORPORATIVO`.
3. Comprueba que `index.html` esté junto a las carpetas `assets`, `css`, `js` y `pages`.
4. Abre `index.html` con **Live Server** o con un servidor web local.

## Organización

- `index.html`: inicio del sitio.
- `pages/`: secciones secundarias (Nosotros, Soluciones, Marcas, Productos, Global, Contacto y Actualidad).
- `css/`: estilos, incluido `hc619-footer.css` para el pie de página unificado.
- `js/`: scripts e interacciones.
- `assets/`: logos, imágenes y códigos QR de WeChat.
- `.vscode/`: preferencias de edición de código.

## Cambios en V6.19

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
