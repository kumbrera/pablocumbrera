# Portfolio de Pablo Cumbrera

La raíz de esta carpeta es la web **ya compilada**: se sube tal cual a GitHub Pages
(repositorio `pablocumbrera`, rama `main`, carpeta `/ (root)`), igual que antes.

## Estructura

    index.html, panel/, build/   portada y caso del Panel Albariza (React compilado)
    step/, marketsnap/, prospector/   casos antiguos en HTML estático (usan assets/site.css)
    assets/panel/                capturas del panel (datos de demostración)
    assets/video/                vídeo del panel (720p)
    media/                       foto, tarjeta del lanyard, fotos del escenario
    cv-pablo-cumbrera.pdf        CV en español  ·  cv-pablo-cumbrera-en.pdf en inglés
    codigo-fuente/               el proyecto React (Vite + Tailwind) para editar la web

## Para cambiar algo

1. Edita en `codigo-fuente/` (textos de la portada en `src/home.tsx`, del panel en `src/panel.tsx`,
   módulos y herramientas en `src/data.ts`).
2. En esa carpeta: `npm install` (solo la primera vez) y `npm run build`.
3. Copia el contenido de `codigo-fuente/dist/` a la raíz de esta carpeta, sustituyendo lo que haya.

Componentes de terceros: Lanyard y Dot Grid de React Bits, Macbook Scroll de Aceternity UI,
Safari, Number Ticker y Word Rotate de Magic UI.
