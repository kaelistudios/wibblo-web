# wibblo.kaeliapps.com

Sitio de Wibblo, publicado con GitHub Pages desde este repo (rama `main`).

- `/` (`index.html`, español), `/en/`, `/fr/` y `/pt/`: página principal de
  Wibblo. Tiene estas secciones: inicio con las insignias oficiales de las
  tiendas, las 12 actividades, fichas de ejemplo, cómo funciona, tutoriales,
  Gratis y Pro, preguntas frecuentes y pie.
  - En el teléfono, la tienda que corresponde va primero y resaltada.
  - La raíz lleva a `/en/`, `/fr/` o `/pt/` a quien tiene el teléfono en esos
    idiomas, salvo que haya elegido idioma en el menú (se recuerda en el
    navegador).
- `/descargar/` (`descargar/index.html`): redirección a la tienda (iPhone/iPad →
  App Store, Android → Google Play, computadora → las dos insignias).
  `/download/` es su alias en inglés y lleva ahí.
- `/privacidad/`: política de privacidad de Wibblo (la que se declara en
  Google Play Console y la que abre la app desde Ajustes).

**Interruptor de Google Play:** Wibblo está en Google Play (producción) y en el App
Store, así que `ajustes.js` tiene `ANDROID_DISPONIBLE = true`: la página principal
muestra las dos insignias y `/descargar/` en Android manda a Google Play. Con
`false` (solo si la ficha de Google dejara de ser pública), se vería «Próximamente en
Google Play» sin la insignia de Google, y `/descargar/` en Android mostraría ese
mensaje con el enlace a la página principal.

La imagen al compartir es `og-wibblo.png` (1200×630).

**No cambiar** `/privacidad/`: es la dirección registrada en App Store Connect
y Google Play. Los términos de uso son el EULA estándar de Apple.

## Editar la página principal

Las 4 páginas se arman con un script, sin dependencias (Python 3.9 o más nuevo):

```bash
python3 fuente/build.py
```

- **Textos:** `fuente/textos/<idioma>.json`. Los nombres y las descripciones de
  las actividades son los mismos de la app (`.arb`).
- **Estilos y comportamiento:** `estilos.css` y `sitio.js` (se editan directo,
  sin volver a armar).
- **Modo claro u oscuro:** por defecto, el del dispositivo. El botón de la barra de arriba (`.theme`) cambia al
  otro y lo recuerda en ese navegador (`localStorage`, clave `wibblo.theme`, sin cookies). Un script corto en el
  `<head>`, antes de los estilos, aplica la elección (`data-theme` en `<html>`) para que no parpadee. Está en las 4
  páginas principales (`fuente/build.py`), `/christmas/` y `/baby-shower/`; los colores oscuros de `estilos.css` van
  dos veces (para el dispositivo y para `data-theme="dark"`). `/privacidad/` y `/descargar/` no tienen barra y siguen
  el modo del dispositivo.
- **Imágenes:**
  - `img/generadores/` y `img/mascota/`: íconos y mascota, tomados de la app.
  - `img/ejemplos/<es|en>/`: fichas reales; fr y pt muestran las de inglés.
  - `badges/`: insignias oficiales de Apple y Google por idioma.
- **Letras:** `fonts/`, con Fredoka y Nunito (SIL OFL) servidas desde este sitio,
  sin Google Fonts.
- **Tutoriales:** capturas de la app en `tutoriales/capturas/<idioma>/`. Para
  agregar un video basta con poner el archivo y su título, sin volver a armar
  la página: ver `tutoriales/LEEME.md`.

**Correo de contacto:** todos los enlaces «Contacto» (pie de las 4 páginas y
`/privacidad/`) van a `soporte+wibblo@kaeliapps.com`, con asunto «[Wibblo] » y la
firma «—\nWibblo web · <idioma>» al final del cuerpo (espacios como `%20`, nunca
`+`). En la página principal lo arma `support_mailto()` en `fuente/build.py`. Para
revisar todos los `.html`:

```bash
node tools/check-mailto.mjs
```

Reglas de los textos: nunca presentar Wibblo como algo para el aula, la escuela
o los maestros, en ningún idioma; nunca usar "Memory" ni "Memorama" (el juego
se llama Parejas / Pairs Game / Paires / Pares); no escribir "próximamente";
y no poner precios, porque cambian por país y por tienda.

El patrón (DNS, repos, cómo agregar otra app) está documentado en el README de
`kaelistudios.github.io`.

## `/christmas/` (campaña de Navidad 2026, publicada el 30 nov 2026)

Página en inglés para los pines de Pinterest: título, 4 fichas reales de la temporada (`christmas/img/`, sacadas de
los PDF de ejemplo de la app), una línea sobre Wibblo y los dos botones de tienda. La imagen al compartir es
`christmas/img/family-bingo-og.jpg` (JPG: no todas las redes leen webp en `og:image`). Se escribe a mano (no la arma
`fuente/build.py`) y no está en el `sitemap.xml`.

- **App Store:** la página de producto personalizada «Christmas» (aprobada el 30 nov 2026):
  `https://apps.apple.com/app/id6819557562?ppid=7a2e2eeb-b025-4c3a-8c45-366dd54d66b9`.
- **Google Play:** la ficha normal de la app. La ficha navideña de Google (`christmas`) se muestra por país, no por
  enlace.
- Después del 6 de enero, quitarla o dejarla sin enlaces de temporada.
- Ningún texto dice «free» ni precios.

## `/baby-shower/` (pines de baby shower, todo el año)

Página en inglés para los pines de Pinterest de baby shower, escrita a mano como `/christmas/` (no la arma
`fuente/build.py`), y sí está en el `sitemap.xml`.

- **Galería:** las 6 fichas de `Claude outputs/publicidad/en/baby_shower/` (las genera
  `tool/generate_marketing_pdfs.dart` con `MKT_SET=baby_shower` en el repo de la app), en `baby-shower/img/`:
  `<nombre>.webp` (1200 px de ancho, la que se abre en grande) y `<nombre>-mini.webp` (480 px).
- **Pasos:** `step-1.webp` a `step-3.webp`, capturas de la app en inglés de
  `integration_test/baby_shower_web_shots_test.dart` (repo de la app).
- **Imagen al compartir:** `baby-shower/img/bingo-girl-og.jpg`.
- **Tiendas:** las fichas normales (no hay página de producto personalizada de baby shower en App Store).
- **Pro:** el aviso dice qué es Pro (dibujos, fondos y contenido de baby shower) y qué deja la versión gratis (5
  fichas por semana con tus palabras, con marca de agua). Sin precios. Nunca «free printable».

