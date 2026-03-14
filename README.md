# Viven AG — Sales Tools PWA

Una app para iPad, iPhone y Mac que incluye:
- **Discovery Call** — 9 secciones de preguntas con scoring de probabilidad de cierre
- **Buyout Calculator** — cálculo de gages y buyouts por actor, medio, país y duración (según SSFV/ACT/SBKV/SSRS)
- **Files** — guardar y cargar sesiones, exportar PDF y Excel

---

## Instalación en 3 pasos

### 1. Subir a Netlify (gratis, 2 minutos)

1. Ir a **https://netlify.com** → Sign up (gratis)
2. En el dashboard: arrastrar toda la carpeta `viven-pwa/` a la zona "Deploy manually"
3. Netlify te da una URL tipo `https://tu-nombre.netlify.app`

### 2. Instalar en iPad

1. Abrir Safari en iPad
2. Ir a la URL de Netlify
3. Tocar el botón **Compartir** (cuadrado con flecha)
4. Tocar **"Añadir a pantalla de inicio"**
5. Nombrarla "Viven" → **Añadir**

La app queda en el home screen, funciona offline, sin barra del browser.

### 3. Instalar en Mac

1. Abrir Safari en Mac
2. Ir a la misma URL
3. Menú **Archivo → Añadir a Dock**

---

## Actualizar la app

Para actualizar: modificar los archivos y volver a hacer drag & drop en Netlify. La URL no cambia.

---

## Funcionamiento offline

La primera vez que se abre con internet, el service worker cachea todo. Después funciona 100% sin red. Los exports de PDF y Excel requieren internet la primera vez para cargar las librerías, luego también quedan cacheadas.

---

## Archivos incluidos

```
viven-pwa/
├── index.html      ← App completa
├── manifest.json   ← Configuración PWA
├── sw.js           ← Service worker (offline)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```
