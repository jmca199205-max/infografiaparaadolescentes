# 🏐 Balonmano Pro — Guía Interactiva

> Herramienta web educativa interactiva sobre balonmano para adolescentes de 13 a 18 años.  
> Desarrollada bajo lineamientos **DUA** y estándares de accesibilidad **WCAG AA**.

---

## 👩‍💻 Autora

**Joshely Camacho Agip**  
Curso: Infografía · Año: 2026

---

## 📋 Descripción

**Balonmano Pro** es una Progressive Web App (PWA) autocontenida en un único archivo `index.html` que presenta de forma visual, interactiva y accesible las reglas oficiales, historia, tácticas y perfiles de jugadores del balonmano según las normas IHF 2022–2023.

Diseñada con estética *dark mode / e-sports* para nativos digitales, aplica la **Teoría Cognitiva de Mayer** (segmentación, coherencia, contigüidad espacial y personalización).

---

## ✨ Características

### Efectos 3D Interactivos
- Campo de partículas 3D animado en el fondo con repulsión al cursor
- Tilt 3D en tarjetas (rotación en perspectiva al pasar el mouse)
- Diagrama SVG de cancha con inclinación 3D interactiva
- Cursor personalizado con punto + anillo con efecto lag

### Secciones de Contenido
| Sección | Descripción |
|---|---|
| 🏆 Hero | Título impactante, tagline y estadísticas clave del juego |
| 🎯 Objetivo | Cómo se juega y reglas de tiempo/pasos |
| 📋 Reglas | Grid de cards: regla de los 3, portería vacía, sanciones |
| 🏟️ Cancha | Diagrama SVG técnico con medidas oficiales IHF |
| 🚀 Técnicas | 6 técnicas de lanzamiento con datos de investigación |
| 📅 Historia | Timeline animado 1898–2023 |
| 👤 Jugadores | Perfiles con barras de habilidades animadas |
| ❓ Quiz | 5 preguntas con feedback constructivo (DUA) |

### PWA
- Service Worker inline (caché offline)
- Web App Manifest embebido
- Toast de instalación

---

## 🎨 Stack Tecnológico

- **HTML5** semántico (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- **CSS3** — Grid, Flexbox, Custom Properties, Glassmorphism
- **JavaScript Vanilla** — Canvas API, IntersectionObserver, animaciones 3D
- **Google Fonts** — Montserrat + Inter
- **Sin dependencias externas de JS**

### Paleta de colores
| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#0A192F` | Fondo principal |
| `--cyan` | `#64FFDA` | Acentos principales |
| `--text` | `#CCD6F6` | Texto principal |
| `--muted` | `#8892B0` | Texto secundario |
| `--red` | `#FF6B6B` | Alertas / errores |

---

## 🚀 Uso

1. Descarga el archivo `index.html`
2. Ábrelo en cualquier navegador moderno (Chrome, Firefox, Edge, Safari)
3. No requiere servidor ni instalación adicional

```bash
# O sirve localmente con cualquier servidor estático
npx serve .
python -m http.server 8000
```

---

## ♿ Accesibilidad

- Contraste WCAG AA mínimo en todos los textos
- Jerarquía de encabezados lógica (H1 → H3)
- Atributos ARIA (`aria-label`, `aria-live`, `aria-hidden`, `role`)
- Soporte `prefers-reduced-motion`
- Áreas táctiles mínimas de 44×44px

---

## 📚 Fuentes de Información

- **Stanford Open Virtual Assistant Lab — STORM Report**  
  [storm.genie.stanford.edu/conversation/137625](https://storm.genie.stanford.edu/conversation/137625)
- **IHF — International Handball Federation** · Reglas 2022–2023
- **EHF — European Handball Federation** · Adjustments 2025/26
- **Olympics.com** · Handball rules and gameplay overview

---

## 📐 Fundamento Pedagógico

Basado en la **Teoría Cognitiva del Aprendizaje Multimedia de Mayer**:

1. **Coherencia** — Diseño minimalista, sin elementos distractores
2. **Segmentación** — Información dividida en cards y secciones
3. **Personalización** — Tono de coach virtual, directo y retador
4. **Contigüidad Espacial** — Textos pegados al diagrama SVG

---

*Herramienta interactiva desarrollada bajo lineamientos DUA y estándares de accesibilidad WCAG.*
