# AutoPro Service — Landing Page

> **Taller mecánico certificado en CDMX** — Diagnóstico honesto, refacciones OEM y garantía por escrito de 12 meses. Cotiza tu servicio en línea y recibe respuesta en menos de 24 horas.

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://villaralan11.github.io/autopro-service/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📸 Vista Previa

### Página Principal (Hero)
![AutoPro Service - Hero Section](preview-main.jpg)

### Servicios (8 especialidades)
![AutoPro Service - Servicios](preview-servicios.jpg)

### Por Qué Elegirnos
![AutoPro Service - Nosotros](preview-nosotros.jpg)

### Proceso de Trabajo (4 pasos)
![AutoPro Service - Proceso](preview-proceso.jpg)

### Galería
![AutoPro Service - Galería](preview-galeria.jpg)

### Testimonios
![AutoPro Service - Testimonios](preview-testimonios.jpg)

### Cotización (Formulario + Contacto rápido)
![AutoPro Service - Cotizar](preview-cotizar.jpg)

### Contacto / Mapa / Horarios
![AutoPro Service - Contacto](preview-contacto.jpg)

## 🚀 Características

- **Diseño responsive** — Mobile-first, dark mode industrial (negro/naranja/amarillo)
- **Formulario de cotización validado** — 7 campos con validación nativa + mensajes de error
- **Timeline interactivo** — Proceso de 4 pasos con línea animada
- **Tarjetas de servicios con hover** — Iconos que cambian a naranja, elevación y borde
- **Galería con zoom** — 4 imágenes con captions overlay
- **Testimonios con avatares reales** — 3 reseñas 5★ + comilla decorativa
- **Tabla de horarios con "hoy" destacado** — Chip verde/rojo según estado
- **Mapa Google Maps en grayscale** — Filtro visual coherente con dark theme
- **Animaciones scroll-driven** — CSS `animation-timeline: view()` + fallback IntersectionObserver
- **Accesibilidad** — Semántica HTML5, ARIA labels, skip links, reduced motion
- **Performance** — Sin dependencias externas, CSS y JS embebidos
- **SEO Ready** — Open Graph, meta tags, estructura semántica

## 🛠️ Stack Tecnológico

- **HTML5** semántico
- **CSS3** con Custom Properties + Grid/Flexbox
- **Vanilla JavaScript** (ES6+)
- **Fuentes**: Bebas Neue (títulos) + Inter (texto) — Google Fonts
- **Iconos**: SVG inline

## 📁 Estructura del Proyecto

```
autopro-service/
├── index.html              # Landing page completa (HTML + CSS + JS)
├── preview-main.jpg        # Vista previa - Hero
├── preview-servicios.jpg   # Vista previa - 8 servicios
├── preview-nosotros.jpg    # Vista previa - 4 razones
├── preview-proceso.jpg     # Vista previa - Timeline 4 pasos
├── preview-galeria.jpg     # Vista previa - 4 fotos
├── preview-testimonios.jpg # Vista previa - 3 testimonios
├── preview-cotizar.jpg     # Vista previa - Formulario + info
├── preview-contacto.jpg    # Vista previa - Mapa + horarios
├── preview-full.jpg        # Página completa
├── LICENSE                 # MIT License
└── README.md
```

## 🌐 Deploy

### Vercel (Recomendado)
1. Arrastra la carpeta `autopro-service` a [vercel.com/drop](https://vercel.com/drop)

### GitHub Pages
1. Settings → Pages → Source: "Deploy from a branch"
2. Branch: `master`, folder: `/ (root)`
3. Tu sitio en `https://villaralan11.github.io/autopro-service/`

### Netlify
1. Arrastra la carpeta a [app.netlify.com/drop](https://app.netlify.com/drop)

## 📝 Secciones Incluidas

| Sección | ID | Descripción |
|---------|-----|-------------|
| Hero | `#inicio` | Headline, stats (15+ años, 12,000+ autos, 4.9★, 12 meses garantía), CTAs |
| Servicios | `#servicios` | 8 tarjetas: aceite, frenos, diagnóstico, alineación, suspensión, A/C, batería, mantenimiento |
| Por Qué Elegirnos | `#nosotros` | 4 cards: técnicos ASE, garantía 12 meses, refacciones OEM, precios transparentes |
| Proceso | `#proceso` | Timeline 4 pasos: diagnóstico → cotización → reparación → entrega con garantía |
| Galería | `#galeria` | 4 fotos reales con captions overlay |
| Testimonios | `#testimonios` | 3 reseñas 5★ con avatares y modelo de auto |
| Cotización | `#cotizar` | Formulario 7 campos + contactos rápidos (tel, WhatsApp, ubicación) |
| Contacto | `#contacto` | Horarios tabla + mapa + info de contacto |

## 🎨 Paleta de Colores (Dark Industrial)

```css
--negro: #111111;        /* Fondo principal */
--gris: #2B2B2B;         /* Secciones alternas */
--naranja: #FF6B00;      /* Acento principal (CTAs, bordes hover) */
--amarillo: #FFC107;     /* Acento secundario (stats, chips, tags) */
--texto: #E9E9E9;        /* Texto principal */
--texto-suave: #A9A9A9;  /* Texto secundario */
--borde: #3A3A3A;        /* Bordes de tarjetas */
--tarjeta: #1B1B1B;      /* Fondo de tarjetas */
```

## 📱 Responsive Breakpoints

- **Desktop**: ≥ 1024px (4 cols servicios, 3 cols testimonios, 2 cols why/contacto)
- **Tablet**: 600px – 1024px (2 cols servicios/testimonios)
- **Mobile**: < 600px (1 col todo, timeline vertical, hero stats 2x2)

## 🔧 Personalización

### Cambiar colores
Edita las variables CSS en `:root` (líneas 20-29 en `index.html`)

### Cambiar textos/contenido
Modifica el HTML directamente en `index.html`

### Cambiar imágenes
Reemplaza las URLs de Unsplash por tus propias fotos de taller

### Conectar formulario a backend
- Cambia el listener `submit` en el script final
- Endpoints sugeridos: Formspree, Netlify Forms, EmailJS, tu API propia
- El formulario ya tiene validación client-side completa

### Añadir Google Analytics / Pixel
Inserta tu código antes del `</head>`

## 📄 Licencia

MIT License — úsalo libremente para tu portafolio o proyectos comerciales.

---

**Hecho con 🔧 en CDMX** — [AutoPro Service](https://github.com/villaralan11/autopro-service)