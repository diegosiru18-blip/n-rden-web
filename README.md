# NÓRDEN — E-commerce Conceptual (Cápsula 01)

> **«Menos ruido. Más identidad.»** · **«Espacio para ser»**

Proyecto conceptual de portafolio y demostración e-commerce desarrollado en **React + TypeScript + Tailwind CSS** para la marca de streetwear contemporáneo minimalista y unisex **NÓRDEN** (Diego Tapia · IDEKREA).

---

## ⚠️ Aviso importante
Este sitio es una **demostración conceptual**. Los precios en CLP, medidas en centímetros, costos/plazos de despacho y gramajes marcados como provisionales están pendientes de validación. **No se procesan pagos reales ni se generan pedidos comerciales.**

---

## 🚀 Cómo ejecutar el proyecto en tu computador

### Requisitos previos
- [Node.js](https://nodejs.org/) (versión 18 o superior)
- Un editor de código como [Visual Studio Code](https://code.visualstudio.com/)

### Pasos
1. Descomprime el archivo `NORDEN_Ecommerce_Fase_8.zip`.
2. Abre la carpeta `norden-ecommerce` en Visual Studio Code.
3. Abre la terminal integrada y ejecuta:
   ```bash
   npm install
   ```
4. Inicia el servidor de desarrollo local:
   ```bash
   npm run dev
   ```
5. Abre la URL que aparece en la terminal (normalmente `http://localhost:5173`) en tu navegador.

### Compilación para producción
```bash
npm run build
npm run preview
```

---

## 🌐 Despliegue en internet (Vercel o Netlify)

### Opción A: Vercel (recomendada)
1. Sube la carpeta `norden-ecommerce` a un repositorio en GitHub.
2. Ingresa a [vercel.com](https://vercel.com/) e importa el repositorio.
3. Verifica que el preset sea **Vite**, comando de build `npm run build` y directorio de salida `dist`.
4. Haz clic en **Deploy**.
5. Actualiza el dominio real en `public/robots.txt` y `public/sitemap.xml`.

### Opción B: Netlify
1. Conecta tu repositorio en [netlify.com](https://www.netlify.com/).
2. Configura Build command: `npm run build` y Publish directory: `dist`.
3. Incluye un archivo `public/_redirects` (ya incluido en este proyecto) para que las rutas de React Router funcionen al recargar la página.

---

## 📁 Estructura principal del proyecto

```text
norden-ecommerce/
├── public/
│   ├── _redirects          # Soporte SPA para Netlify
│   ├── robots.txt          # Reglas de rastreo SEO
│   └── sitemap.xml         # Mapa del sitio XML
├── src/
│   ├── components/         # Layout, SEO, galería y tarjetas
│   ├── config/             # Configuración central (site.config.ts)
│   ├── context/            # Estado global del carrito (localStorage)
│   ├── data/               # Productos, tallas y FAQ
│   ├── pages/              # Inicio, Catálogo, Ficha, Carrito, Checkout, etc.
│   ├── styles/             # Tailwind CSS y estilos globales
│   └── utils/              # Formateo de precios CLP
├── index.html              # Metadatos, Open Graph y Google Fonts
├── QA_CHECKLIST.md         # Lista de verificación funcional y de accesibilidad
└── vercel.json             # Soporte SPA para Vercel
```

---

## 🎨 Identidad visual implementada
- **Paleta:** `#F8F7F4` (Blanco cálido), `#E8E5DF` (Hueso/Arena), `#A6A6A1` (Gris mineral), `#414141` (Grafito), `#171717` (Negro carbón).
- **Tipografías:** `Space Grotesk` (títulos) y `DM Sans` (cuerpo).
