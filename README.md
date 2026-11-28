# Órbita · Mi estrella favorita

Un universo para Valeria, de Sebas. Abre **index.html** con doble clic. Si recibiste un ZIP, elige **Extraer todo** antes de abrir la página. Conserva las carpetas junto al archivo.

## Antes de dárselo a Vale

La carta contiene las palabras que aprobaste, incluida la firma «Sebas». La bienvenida, las razones, los sobres y los planes son textos propuestos a partir de lo que contaste. Revísalos una vez leyéndolos en voz alta.

1. Escucha el regalo con **Toca para empezar**. El botón de sonido de arriba permite pausar. Al cambiar de destino se mantiene la pausa. La pequeña bocina abre el volumen.
2. Las cinco grabaciones están incluidas como copias M4A con audio AAC a 192 kbps para el celular. **Toca para empezar** inicia **Glimpse of Us**. Las demás suenan al entrar en su apartado.
3. La galería incluye cuatro ilustraciones. Puedes sustituirlas por fotos de ustedes cuando quieras. No se ha puesto una fecha de aniversario inventada.
4. Visita los nueve destinos para encender las estrellas. La sorpresa se abre desde el pie del mapa. Las visitas y los planes marcados se guardan en el navegador de quien explora. Para probar desde cero, abre una ventana privada.

## El único archivo que necesitas editar

Abre **js/content.js** con el Bloc de notas. Busca **// CAMBIAR:** para encontrar cada bloque. Edita el texto entre comillas, guarda con **Ctrl + S** y recarga la página. Mantén las comas, las llaves y los corchetes. Puedes usar comillas españolas «así» dentro de un texto.

Los campos de cada bloque controlan los nombres, la carta, sus gustos, las fotos, la playlist, las razones, los sobres, la historia, los juegos, los planes, la sorpresa y la paleta. Los nueve identificadores del mapa también se usan en la navegación. Por ejemplo, al añadir **#carta** o **#galeria** al final de la dirección se abre ese apartado.

### Cambiar una de las cinco grabaciones

1. Las cinco canciones ya están preparadas. Para sustituir una, copia el nuevo M4A (audio AAC) o MP3 en **assets/music/**.
2. Al principio de **js/content.js**, busca **misAudios**. Actualiza el nombre del archivo en la línea del tema que cambies, incluida la extensión.
3. Guarda los cambios, recarga la página y toca **Toca para empezar**. Al cambiar de apartado baja el volumen de una pista y sube el de la siguiente. Cuando se repite la canción, continúa en el mismo punto. La pausa se respeta hasta que vuelvas a pulsar reproducir.

| Archivo incluido | Dónde suena |
|---|---|
| glimpse-of-us.m4a | Bienvenida, mapa y reproductor |
| like-you-do.m4a | Carta, razones y sorpresa final |
| slow-dancing-in-the-dark.m4a | Fotos e historia |
| young-dumb-and-broke.m4a | Gustos, juegos y planes juntos |
| cry.m4a | Sobres «Ábrelo cuando…» |

Los archivos de la carpeta permiten escuchar el regalo sin conexión. Al publicarlo, sube la carpeta completa para incluir la música.

### Cambiar la música de un destino

Cada canción de **canciones** tiene un identificador único, un título, un artista, una dedicatoria, un archivo y una portada opcional. Copia una fila y cambia los datos para añadir otra canción. Guarda sus portadas en **assets/covers/**, idealmente JPG cuadradas de 600 × 600 px. Puedes dejar vacía la portada para usar el vinilo ilustrado.

Busca **musicaPorDestino**. Por ejemplo, `carta:"joji"` usa la canción de Joji en la carta. Para usarla en todos los destinos, pon **joji** en cada asignación. Mientras la canción no tenga un archivo configurado, suena el piano del apartado o **alternativaLocal**. La lista de canciones también ofrece reproducción aleatoria.

### Cambiar las ilustraciones por fotos

Copia las imágenes en **assets/photos/**. Se recomiendan JPG o WebP de unos 1200–1600 px de lado largo, preferentemente de menos de 500 KB cada una. En **fotos** sustituye una fila por algo así:

```js
{ archivo:"assets/photos/paseo.jpg", pie:"La ventana es tuya, amor.", fecha:"Nuestro primer paseo", alt:"Los dos junto a la ventana del bus" }
```

El texto **alt** describe la imagen para alguien que no pueda verla. La fecha puede quedar vacía. Pon comas entre las filas. El memorama usa hasta las seis primeras imágenes de la galería. Se puede deslizar el álbum con el dedo y tocar una polaroid para ampliarla.

Al abrir una web con doble clic, el navegador no puede enumerar las carpetas de tu equipo. Por eso, cada foto o canción que copies después debe tener su fila en **content.js**. Respeta mayúsculas y minúsculas en los nombres.

### Fechas y extras

- En **fechaInicio**, escribe el día y la hora desde que quieres contar. Por ejemplo, para las seis y media de la tarde en Perú usa el formato **2025-04-18T18:30:00-05:00**. La fecha es de ejemplo. Dejándola vacía, la historia muestra únicamente sus paradas.
- **fechaSecreta** permite abrir la sorpresa ingresando una fecha especial. El formato es **AAAA-MM-DD**. Déjala vacía si prefieres que se abra solo con las nueve visitas.
- Un sobre puede llevar una **foto** o una **cancion**. En la canción escribe su identificador, como **carta**.
- En **extras**, usa **true** para encender un efecto y **false** para apagarlo. La pregunta romántica final y su botón juguetón están desactivados. El modo de movimiento reducido del dispositivo tiene prioridad sobre las animaciones.
- La gaseosa escondida en el cielo guarda el mensaje **secreto**.

## Publicar y compartir

**Opción rápida con Netlify.** Entra a [Netlify Drop](https://app.netlify.com/drop) con tu cuenta y arrastra la carpeta **Orbita** ya descomprimida. Dentro debe verse **index.html** junto a **assets**, **js** y **css**. Abre la dirección que te asigne Netlify y pruébala desde el celular. Para actualizarla, vuelve a cargar la carpeta desde la sección de despliegues del mismo sitio. [Documentación de Netlify](https://docs.netlify.com/deploy/create-deploys/#drag-and-drop)

**Opción con GitHub Pages.** En una cuenta gratuita crea un repositorio público y carga el contenido de **Orbita** en la raíz. En **Settings → Pages → Build and deployment**, elige **Deploy from a branch**, la rama **main** y la carpeta **/(root)**. Guarda y espera a que se publique. La URL aparecerá en Pages. [Guía de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Al publicar, las personas con el enlace podrán abrir el regalo. **noindex** solicita a los buscadores que omitan la página. Es un regalo estático y la fecha secreta forma parte del juego. Tanto los archivos publicados como los mensajes pueden ser consultados por quien tenga acceso al sitio.

### Preparar la miniatura de WhatsApp sin editar HTML

1. Publica una vez para obtener la dirección definitiva de la carpeta. La portada incluida es **assets/covers/orbita.jpg** y mide **1200 × 630 px**.
2. Abre tu página local y añade **#publicar** al final de la dirección. En el formulario, escribe la URL completa de tu sitio, incluida su subcarpeta si usas GitHub Pages. También puedes dejarla guardada en **urlPublica** de **content.js**. Para utilizar otra portada, cambia **portadaSocial** en ese mismo archivo.
3. Pulsa **Descargar index.html**. Sustituye el **index.html** de la carpeta **Orbita** por el descargado y publica esa misma carpeta otra vez. El archivo generado lleva la URL absoluta de la portada en la etiqueta **og:image**, además del título. Así los lectores de vistas previas pueden obtenerla directamente.
4. Comparte la dirección de inicio, sin **#publicar**. WhatsApp puede guardar temporalmente una miniatura anterior.

### Hacer un QR

Abre la dirección **publicada** en Chrome. En el menú de los tres puntos, elige **Transmitir, guardar y compartir → Crear código QR**. Descarga la imagen y escanéala con el celular para comprobar que abre el regalo. [Ayuda de Chrome](https://support.google.com/chrome/answer/10051760?hl=es)

### Prueba rápida

Entra a la carta, pulsa **Abrir mi carta** y comprueba la firma. Vuelve al mapa, desliza una foto, pausa la música y entra en otro apartado. Prueba un sobre, completa el quiz y marca un plan. Al recargar en el mismo navegador se conservarán tus estrellas y las casillas marcadas, siempre que el dispositivo permita el almacenamiento local.
