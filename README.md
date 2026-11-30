# CODEPA Turnos 2027

Aplicación web instalable (PWA) para consultar el calendario laboral de 2027. Funciona sin conexión después de la primera visita. Solo usa HTML, CSS y JavaScript nativo, sin dependencias externas.

## Archivos

```text
codepa-turnos-2027/
├── index.html
├── manifest.webmanifest
├── service-worker.js
├── README.md
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    └── apple-touch-icon.png
```

## 1. Crear el repositorio

1. Entra en GitHub e inicia sesión.
2. Pulsa **New repository**.
3. Nombre del repositorio: `codepa-turnos-2027`.
4. Déjalo en **Public** (GitHub Pages gratuito lo necesita en cuentas gratuitas).
5. Pulsa **Create repository**.

## 2. Subir los archivos

1. En el repositorio nuevo, pulsa **uploading an existing file** (o **Add file → Upload files**).
2. Descomprime el ZIP y arrastra **el contenido de la carpeta** `codepa-turnos-2027` (`index.html`, `manifest.webmanifest`, `service-worker.js`, `README.md` y la carpeta `icons`). `index.html` debe quedar en la raíz del repositorio, no dentro de otra carpeta.
3. Pulsa **Commit changes**.

## 3. Activar GitHub Pages

1. Ve a **Settings → Pages**.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. En **Branch**, elige `main` y la carpeta `/ (root)`. Pulsa **Save**.
4. Espera uno o dos minutos. La app quedará en:

   `https://USUARIO.github.io/codepa-turnos-2027/`

   (sustituye `USUARIO` por tu nombre de usuario de GitHub).

## 4. Instalar en Android

1. Abre la dirección en **Chrome**.
2. Espera a que cargue por completo.
3. Pulsa el menú (⋮) y elige **Instalar aplicación** (o **Añadir a pantalla de inicio**).
4. Confirma. Aparecerá el icono «CODEPA Turnos» en tu pantalla de inicio.

## 5. Instalar en iPhone

1. Abre la dirección en **Safari** (otros navegadores no permiten instalar en iPhone).
2. Pulsa el botón **Compartir** (cuadrado con flecha hacia arriba).
3. Elige **Añadir a pantalla de inicio**.
4. Pulsa **Añadir**.

## 6. Actualizar la aplicación

1. Cambia los archivos que necesites en el repositorio (por ejemplo, un turno en `index.html`).
2. En `service-worker.js`, sube el número de la línea `const VERSION = '2027.1.0';` (por ejemplo, a `2027.1.1`). Sin este paso, el móvil puede seguir usando la copia guardada.
3. Guarda los cambios con **Commit changes**. GitHub Pages tarda uno o dos minutos en publicarlos.
4. Abre la app con conexión. Detecta la versión nueva, la descarga y se recarga una vez. Si no ocurre, ciérrala del todo y vuelve a abrirla.

## Notas

- Los turnos y festivos están en `index.html`, en las listas `RNG` (turnos por rangos de fechas) y `HOL` (festivos).
- Los festivos tienen prioridad sobre los turnos. Los sábados y domingos nunca llevan turno.
- Los días laborables sin turno aparecen como «Sin turno asignado».
- Todas las rutas son relativas, por lo que la app funciona en cualquier subcarpeta de GitHub Pages.
