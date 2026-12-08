# Mis Finanzas · App web instalable (PWA)

Misma app y mismo diseño, instalable en el iPad o iPhone con su propio icono, abre a pantalla completa y funciona **sin conexión**.
Los datos se guardan **solo en tu dispositivo** (no se envían a ningún servidor).

## Contenido
- `index.html` — la app completa
- `manifest.webmanifest` — nombre, icono y modo pantalla completa
- `sw.js` — guarda la app para usarla sin internet
- `icons/` — iconos de la pantalla de inicio

## 1. Publicarla (una sola vez, gratis)
Una PWA tiene que abrirse desde una dirección **https**. La forma más sencilla, desde el mismo iPad:

**GitHub Pages**
1. Crea una cuenta gratis en https://github.com (Safari).
2. Toca **+ › New repository**, nombre `mis-finanzas`, marca **Public** y **Create repository**.
3. Toca **uploading an existing file** y sube `index.html`, `manifest.webmanifest`, `sw.js` y la carpeta `icons` (descomprime el zip en la app Archivos primero). Toca **Commit changes**.
4. Ve a **Settings › Pages**, en *Branch* elige `main` y `/ (root)`, **Save**.
5. Espera 1–2 minutos: tu app estará en `https://TU-USUARIO.github.io/mis-finanzas/`.

*Alternativa desde una computadora:* entra a https://app.netlify.com/drop y arrastra la carpeta `MisFinanzas-PWA`.

> El código es público pero **tus datos no**: se guardan en el almacenamiento privado de Safari en tu iPad.

## 2. Instalar el acceso directo en el iPad
1. Abre la dirección en **Safari**.
2. Toca **Compartir** (cuadro con flecha) › **Añadir a pantalla de inicio** › **Añadir**.
3. Abre **Finanzas** desde el icono: se ve a pantalla completa, sin barra de Safari.

## 3. Pasar tus datos desde la versión de Claude
1. En la versión de Claude: **Configuración › Copias de seguridad › Exportar copia (.json)**.
2. En la app instalada: **Configuración › Restaurar copia** y elige ese archivo.

## 4. Cuidar tus datos
- Exporta una copia de seguridad cada cierto tiempo (Configuración › Exportar copia). Guárdala en Archivos o iCloud Drive.
- Si borras la app de la pantalla de inicio, o borras los datos de Safari, se pierden los datos guardados en ella: restaura la copia.
- Excel y PDF: la primera vez necesitan internet para descargar sus librerías; después funcionan sin conexión.

## 5. Actualizar la app
1. Reemplaza `index.html` en GitHub (Add file › Upload files).
2. En `sw.js` cambia `mis-finanzas-v2` por `mis-finanzas-v3` (y así sucesivamente) y súbelo también.
3. Al abrir la app aparecerá «Hay una nueva versión» › **Actualizar**. Tus datos se conservan.
