# 📐 TRAZO.DT — Plataforma Educativa de Dibujo Técnico e Ingeniería

> *"El dibujo técnico tiene por objeto representar con exactitud sobre una hoja de dos dimensiones los objetos que tienen tres y que son susceptibles de una definición rigurosa."*  
> — Gaspard Monge (1746–1818)

Plataforma web educativa, interactiva y responsiva dedicada al **Dibujo Técnico**: desde sus orígenes en códices y pergaminos hasta las herramientas de precisión, planos PDF reales de ingeniería, normativa internacional ISO/DIN/ASME y aplicaciones industriales CAD/BIM.

---

## 🎯 Descripción General

El proyecto combina una **estética futurista de ingeniería** (azul marino, azul eléctrico, cian luminoso, negro profundo y gris oscuro con efectos reactivos al cursor) con una **sección histórica de identidad medieval propia** (pergaminos envejecidos, tinta sepia, pan de oro e ilustraciones antiguas).

### Páginas incluidas (5 Módulos)

| Módulo | Archivo | Descripción |
|--------|---------|-------------|
| **01. Inicio** | `index.html` | Hero futurista, tablero de precisión interactivo dual (SVG animado / Lámina Studio), pilares del dibujo técnico y métricas del portal |
| **02. Historia** | `historia.html` | **Códice Medieval**: línea de tiempo interactiva con estética de pergamino, tonos sepia, dorado, letras capitales iluminadas e ilustraciones antiguas |
| **03. Herramientas** | `herramientas.html` | Instrumentos tradicionales (compás, escuadras, escalímetro, estilógrafos), software CAD/BIM/EDA y **calculadora interactiva de escalas ISO 5455 y ángulos** |
| **04. Galería y PDFs** | `galeria.html` | Galería filtrable con visor Lightbox (modo normal y Cianotipo/Blueprint) + **biblioteca verificada de 7 documentos PDF reales de planos en Internet** |
| **05. Aplicaciones** | `aplicaciones.html` | Explorador interactivo por industria: Arquitectura/BIM, Mecánica/GD&T, Ingeniería Civil/Topografía, Electrónica PCB y Diseño de Producto |

---

## 🛠️ Stack Tecnológico e Interactividad

| Tecnología | Uso en el proyecto |
|------------|--------------------|
| **HTML5 Semántico** | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<dialog>` accesible |
| **CSS3 Modular** | `estilos-principales.css` (estructura), `futurista-tema.css` (tema oscuro luminoso), `historia-medieval.css` (estética códice medieval) |
| **JavaScript (ES2020)** | Vanilla JS modular en `js/aplicacion.js` sin dependencias externas ni build step |
| **Canvas HUD (`#cadBgCanvas`)** | Malla técnica interactiva de nodos que reacciona al movimiento del cursor y genera ondas al hacer clic |
| **Cursor Spotlight & 3D Tilt** | Halo luminoso (`#cursorAura`), foco radial dinámico en tarjetas (`--mx`, `--my`) e inclinación 3D al puntero |
| **Google Fonts** | `Space Grotesk`, `Inter`, `JetBrains Mono` (futurista) · `Cinzel` y `Cormorant Garamond` (códice medieval) |

> **Sin dependencias de build.** Funciona directamente en el navegador o mediante servidor estático local.

---

## 🎨 Paletas de Diseño

### Plataforma Futurista (`css/futurista-tema.css`)
- **Negro Profundo / Vacío**: `#04070D`
- **Gris Oscuro / Superficies**: `#0B1120` / `#0F172A`
- **Azul Marino**: `#0A192F`
- **Azul Eléctrico**: `#2563EB` / `#3B82F6`
- **Cian Luminoso**: `#06B6D4` / `#22D3EE` / `#67E8F9`
- **Texto de Alto Contraste**: `#F8FAFC` / `#CBD5E1`

### Sección Histórica Medieval (`css/historia-medieval.css`)
- **Pergamino Envejecido**: `#F7EED7` / `#EFE0BE` / `#DFC89A`
- **Tinta Sepia**: `#2A1B10` / `#432C1B`
- **Pan de Oro**: `#C59B27` / `#D4AF37`
- **Lacre Carmesí**: `#7F1D1D`

---

## 📁 Estructura de Carpetas

```text
dibujo-tecnico Guachilema/
├── index.html                                      # Módulo 01: Inicio y tablero CAD
├── historia.html                                   # Módulo 02: Códice histórico medieval
├── herramientas.html                               # Módulo 03: Instrumentos y calculadora de escalas
├── galeria.html                                    # Módulo 04: Galería filtrable + PDFs reales
├── aplicaciones.html                               # Módulo 05: Aplicaciones por disciplina
│
├── css/
│   ├── estilos-principales.css                     # Layout base, retícula y responsividad
│   ├── futurista-tema.css                          # Tema oscuro futurista y efectos luminosos
│   └── historia-medieval.css                       # Estética de pergamino y códice medieval
│
├── js/
│   └── aplicacion.js                               # Datos, filtros, lightbox, calculadora y efectos cursor
│
├── assets/
│   └── imagenes/                                   # Imágenes técnicas, medievales y de planos
│       ├── portada-tablero-isometrico.jpg
│       ├── historia-evolucion-dibujo.jpg
│       ├── medieval-pergamino-geometria.jpg
│       ├── medieval-leonardo-ingenio.jpg
│       ├── herramientas-tradicionales.jpg
│       ├── aplicaciones-ingenieria-multidisciplinar.jpg
│       ├── plano-acoplamiento-isometrico.jpg
│       ├── plano-despiece-caja-reductora.jpg
│       ├── plano-corte-valvula-hidraulica.jpg
│       ├── plano-arquitectura-planta-estudio.jpg
│       ├── plano-detalle-constructivo-cubierta.jpg
│       └── plano-puente-ingenieria-civil.jpg
│
├── Guachilema/
│   └── Guachilema.png                              # Imagen de crédito del autor
│
├── README.md
└── .gitignore
```

---

## 📄 Documentos PDF Reales Integrados (`galeria.html`)

La sección de planos PDF enlaza a documentos reales y públicos verificados en Internet:
1. **Manual de Normas de Dibujo de Ingeniería** — *NASA Goddard Space Flight Center* (`GSFC-X-673-64-1F.pdf`)
2. **Disposición General de Puente Estructural** — *Gobierno de British Columbia*
3. **Plantillas Normalizadas de Láminas ISO 5457 (A0–A4)** — *Wikimedia Commons*
4. **Plano Arquitectónico de Vivienda Unifamiliar** — *Municipality of North Cowichan*
5. **Fundamentos de Planos de Trabajo en Ingeniería** — *NASA S3VI*
6. **Juego Completo de Planos Constructivos y Estructurales** — *Tarlac State University*
7. **Planos de Edificación de Uso Mixto** — *Dominguez Design-Build*

---

## ⚙️ Ejecución Local

```bash
# Clonar el repositorio
git clone https://github.com/erick-guachilema/Dibujo-Tecnico-.git

# Entrar al directorio
cd Dibujo-Tecnico-

# Opción A: abrir index.html directamente en el navegador
# Opción B: levantar un servidor estático local
python -m http.server 8080
```

---

## 👨‍💻 Autor

**ERICK GUACHILEMA**  
Proyecto educativo de Dibujo Técnico e Ingeniería Gráfica (`TRAZO.DT`).
