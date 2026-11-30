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

**Google Play todavía no:** mientras Google no apruebe Wibblo en producción,
`ajustes.js` tiene `ANDROID_DISPONIBLE = false`. Así, la página principal
muestra «Próximamente en Google Play» (sin la insignia ni el enlace de Google)
y `/descargar/` en Android muestra ese mensaje con el enlace a la página
principal. El día que aprueben: cambiar a `true`, commit y push (no hace falta
volver a armar nada).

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

## `/christmas/` (campaña de Navidad 2026, rama `christmas`, sin publicar)

Página en inglés para los pines de Pinterest: título, 4 fichas reales de la temporada (`christmas/img/`, sacadas de
los PDF de ejemplo de la app), una línea sobre Wibblo y los dos botones de tienda. Se escribe a mano (no la arma
`fuente/build.py`) y no está en el `sitemap.xml`.

- **App Store:** la página de producto personalizada «Christmas» (aprobada el 30 nov 2026):
  `https://apps.apple.com/app/id6819557562?ppid=7a2e2eeb-b025-4c3a-8c45-366dd54d66b9`.
- **Google Play:** la ficha normal de la app. La ficha navideña de Google (`christmas`) se muestra por país, no por
  enlace.
- Se mezcla a `main` solo cuando la 1.0.2 esté aprobada en las dos tiendas. Después del 6 de enero, quitarla o
  dejarla sin enlaces de temporada.
- Ningún texto dice «free» ni precios.
