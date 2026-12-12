# Portafolio — Pedro Giovanni Ricra Figueroa

> Portafolio personal de una sola página: estudiante de Ingeniería de Sistemas (VIII ciclo relativo, Universidad Nacional de Ucayali), desarrollo full-stack, aplicaciones web progresivas offline, software de escritorio y aseguramiento de calidad (QA). Construido con HTML5 semántico, CSS3 con tokens de diseño y JavaScript ES6+ modular sin dependencias externas ni compiladores.

[![Estado: activo](https://img.shields.io/badge/Estado-activo-294635?style=flat-square)](https://github.com/TeVerde29/Portafolio)
[![Producción: Vercel](https://img.shields.io/badge/Producci%C3%B3n-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://portafolio-pedro-ricra.vercel.app/)
[![Espejo: GitHub Pages](https://img.shields.io/badge/Espejo-GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)](https://teverde29.github.io/Portafolio/)
[![HTML5 + CSS3](https://img.shields.io/badge/Frontend-HTML5_%2B_CSS3-dd4b25?style=flat-square&logo=html5&logoColor=white)](index.html)
[![JavaScript: ES6+](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-f7df1e?style=flat-square&logo=javascript&logoColor=black)](app.js)
[![Build: No requerido](https://img.shields.io/badge/Build-No_requerido-4F7256?style=flat-square)](app.js)
[![Diseño: Matcha Editorial](https://img.shields.io/badge/Dise%C3%B1o-Matcha_Editorial-AFC49A?style=flat-square)](styles.css)

---

## Capturas

| UNUmbral (Horario Semanal) | UNUmbral (Control de Notas) |
|---|---|
| ![Horario semanal de clases en UNUmbral](assets/unumbral-horario.png) | ![Control de notas y cursos en UNUmbral](assets/unumbral-cursos.png) |

| Reportes UNU (Campus Universitario) | CV Generador (Editor A4 en Vivo) |
|---|---|
| ![Feed de reportes e incidencias del campus en Reportes UNU](assets/unu-inicio-estudiante.png) | ![Editor de datos del CV Generador con el currículum A4 en vivo](assets/cvgen-editor.png) |

| RotaStock Plus (Control de Almacén) | UNUmbral (Vista en Celular) |
|---|---|
| ![Panel de control de RotaStock Plus con KPIs y gráficos](assets/rota-panel.png) | ![Vista de UNUmbral en dispositivo móvil](assets/unumbral-movil.png) |

Reclutadores de talento técnico, líderes de ingeniería y colaboradores exploran los seis sistemas publicados con código abierto o demostraciones interactivas, descargan el currículum profesional actualizado en formato PDF o Word, y consultan las credenciales y certificaciones técnicas en bases de datos relacionales.

---

## Tabla de contenidos

1. [Descripción](#descripción)
2. [Acceso y producción](#acceso-y-producción)
3. [Sistemas presentados](#sistemas-presentados)
4. [Características principales](#características-principales)
5. [Stack tecnológico](#stack-tecnológico)
6. [Arquitectura del proyecto](#arquitectura-del-proyecto)
7. [Instalación y uso](#instalación-y-uso)
8. [Requisitos del sistema](#requisitos-del-sistema)
9. [Flujo de desarrollo y estándares de código](#flujo-de-desarrollo-y-estándares-de-código)
10. [Licencia](#licencia)
11. [Autor](#autor)

---

## Descripción

El portafolio expone proyectos de software completos desarrollados para resolver problemáticas del entorno universitario, logístico y empresarial en Pucallpa (Perú). En lugar de maquetas estáticas o plantillas comerciales predefinidas, el sitio fue implementado desde cero siguiendo el sistema de diseño "Matcha Editorial" con una paleta de bajo contraste basada en tonos matcha, oliva y marfil (`#111A13` en tema oscuro y `#F7F8F1` en tema claro).

El proyecto prioriza la ligereza y la portabilidad:
- **Cero dependencias y sin empaquetadores:** No utiliza Node.js para compilar ni frameworks en el cliente. Todo el ciclo de vida se resuelve mediante archivos estándar (`index.html`, `styles.css`, `app.js`), garantizando carga instantánea tanto en Vercel como en GitHub Pages.
- **Manejo de estado visual nativo:** Alternancia de temas claro/oscuro mediante variables CSS con persistencia en `localStorage` y detección de `prefers-color-scheme`.
- **Galería interactiva (Lightbox):** Modal accesible de captura de evidencias por teclado (`Escape`, `ArrowLeft`, `ArrowRight`) con precarga de imágenes contiguas para 6 proyectos con 35 imágenes de soporte.
- **Canal de contacto funcional:** Formulario asíncrono por `fetch` con envío a FormSubmit y respaldo transparente hacia el cliente de correo predeterminado (`mailto:`).

---

## Acceso y producción

| Recurso | Plataforma | Enlace / Ubicación |
|---|---|---|
| **Sitio en Producción** | Vercel | [https://portafolio-pedro-ricra.vercel.app/](https://portafolio-pedro-ricra.vercel.app/) |
| **Espejo de Respaldo** | GitHub Pages | [https://teverde29.github.io/Portafolio/](https://teverde29.github.io/Portafolio/) |
| **Currículum Vitae (PDF)** | Descarga directa | [CV/CV - RFPG.pdf](CV/CV%20-%20RFPG.pdf) |
| **Currículum Vitae (Word)** | Descarga directa | [CV/CV - RFPG.docx](CV/CV%20-%20RFPG.docx) |
| **Certificado MySQL** | TodoCode Academy | [CV/Certificado - TodoCode MySQL.pdf](CV/Certificado%20-%20TodoCode%20MySQL.pdf) |

---

## Sistemas presentados

El portafolio exhibe ocho aplicaciones desarrolladas y mantenidas de forma independiente:

| Proyecto | Tipo / Dominio | Stack Principal | Demo / Repositorio |
|---|---|---|---|
| **Reportes UNU** | Gestión de campus universitario | Angular 19, TypeScript, Node.js, MySQL | [Demo](https://reportes-unu.vercel.app/) · [Código](https://github.com/TeVerde29/Reportes_UNU) |
| **UNUmbral** | Horarios, notas y tareas sin conexión | JavaScript ES6+, Dexie.js (IndexedDB), Capacitor, Pako Zlib | [Demo PWA](https://teverde29.github.io/UNUmbral/) · [Código](https://github.com/TeVerde29/unumbral) |
| **CV Generador** | Editor de currículums 100% en navegador | Angular 19, TypeScript, SCSS, docx, jsPDF | [Demo](https://cv-generador-ricra.vercel.app/) · [Código](https://github.com/TeVerde29/CV-Generador) |
| **RotaStock Plus** | Control de inventario FIFO offline | Electron 30, JavaScript Vanilla, SQLite WAL, JSON | [Instalador v2.0.2](https://github.com/TeVerde29/RotaStock-Plus/releases/tag/v2.0.2) · [Código](https://github.com/TeVerde29/RotaStock-Plus) |
| **El Frejolito** | Vitrina web gastronómica | HTML5, CSS3, Tailwind Play CDN, GSAP 3.12, Lenis | [Demo](https://teverde29.github.io/pagina-web-el-frejolito/) · [Código](https://github.com/TeVerde29/pagina-web-el-frejolito) |
| **Asignador Heurístico** | Optimización geoespacial | JavaScript Vanilla, Leaflet Maps, Ruteo OSRM, VAM/MODI | [Demo](https://teverde29.github.io/Asignador-Heuristico-de-Redes-Logisticas/) · [Código](https://github.com/TeVerde29/Asignador-Heuristico-de-Redes-Logisticas) |
| **JANKEN — The Card Duel** | Juego 1v1 P2P en navegador | JavaScript ES6+, WebRTC (PeerJS), HTML5, CSS3 | [Demo](https://teverde29.github.io/janken-poker/) · [Código](https://github.com/TeVerde29/janken-poker) |
| **DetectIA** | Reconocimiento de dígitos manuscritos | Flask, ONNX Runtime, CNN / SVM, Kotlin (Android) | [Código](https://github.com/TeVerde29/DetectIA) |

---

## Características principales

- **Hero interactivo con red de partículas:** Lienzo Canvas HTML5 con simulación de nodos interconectados, respuesta al movimiento del cursor y desactivación automática si el usuario tiene activada la preferencia del sistema `prefers-reduced-motion`.
- **Estructura editorial numerada (01 a 06):** Secciones estructuradas (*Sobre mí*, *Habilidades*, *Proyectos*, *Experiencia*, *Educación & Certificaciones*, *Contacto*) con animaciones de entrada progresivas mediadas por `IntersectionObserver`.
- **Tarjetas alternadas en zigzag:** Presentación balanceada entre capturas de pantalla de interfaz y ficha técnica detallada (problema, solución, chips de tecnologías, enlaces a demo/código y galería emergente).
- **Visor Lightbox desacoplado:** Galería flotante modal con conteo numérico de fotografías, descripción textual de cada captura, navegación circular y bloqueo temporal del scroll del documento.
- **Sección de Habilidades por especialidad:** Agrupación visual en seis categorías (*Lenguajes*, *Frontend & UI*, *Backend & APIs*, *Bases de Datos*, *Escritorio & Logística*, *Testing & Metodologías*).
- **Línea de tiempo profesional:** Resumen de las prácticas pre-profesionales en la Oficina de Tecnología de la Información (OTI) de la Universidad Nacional de Ucayali y la actividad de desarrollo de software independiente.
- **Bloque de Educación y Certificaciones:** Acreditación de estudios de pregrado en Ingeniería de Sistemas, reconocimientos en concursos nacionales de programación competitiva (1.er puesto CONEIMERA 2024) y certificación técnica verificable en bases de datos relacionales con MySQL de TodoCode Academy.

---

## Stack tecnológico

| Capa / Módulo | Tecnología | Versión / Tipo | Función en el Proyecto |
|---|---|---|---|
| **Estructura** | HTML5 Semántico | Estándar W3C | Jerarquía semántica de la página, puntos de anclaje de navegación y accesibilidad. |
| **Estilos & Diseño** | CSS3 Nativo | Tokens `:root` / `data-theme` | Variables de color Matcha Editorial, diseño responsivo (`1020px` y `860px`) y componentes visuales. |
| **Tipografía** | Google Fonts | Space Grotesk / Manrope / Inter | Titulares estructurados, textos legibles de párrafo y etiquetas de interfaz. |
| **Iconografía** | Google Material Symbols | Outlined | Iconos vectoriales para botones de acción, métricas e insignias de contacto. |
| **Lógica de Cliente** | JavaScript (ES6+) | Vanilla (un único IIFE) | Controlador de tema, observadores de scroll, canvas de partículas, lightbox y formulario. |
| **Servicio de Correo** | FormSubmit AJAX | API REST | Recepción y entrega de mensajes del formulario web directamente a la bandeja de correo. |

---

## Arquitectura del proyecto

```
Portafolio/
├── index.html                           # Estructura semántica, metadatos SEO y marcado de las 6 secciones
├── styles.css                           # Variables CSS de tema (dark/light), layout responsivo y componentes
├── app.js                               # IIFE: partículas hero, scrollspy, reveals, lightbox y envío de formulario
├── CV/                                  # Documentos oficiales de currículum y certificaciones
│   ├── CV - RFPG.pdf                    # Currículum Vitae oficial en PDF para descarga de los botones
│   ├── CV - RFPG.docx                   # Currículum Vitae en formato editable Microsoft Word
│   ├── Certificado - TodoCode MySQL.pdf # Certificado de TodoCode Academy (Bases de Datos con MySQL)
│   └── Certificado - TodoCode MySQL.html# Credencial web completa del certificado de TodoCode
└── assets/                              # Recursos gráficos locales y capturas de proyectos
    ├── foto.png                         # Retrato del hero
    ├── unumbral-*.png                   # 7 capturas de la aplicación UNUmbral
    ├── unu-*.png                        # 8 capturas del sistema Reportes UNU
    ├── cvgen-*.png                      # 7 capturas del editor de CV Generador
    ├── rota-*.png                       # 8 capturas del software de inventario RotaStock Plus
    ├── frejolito-*.png                  # 4 capturas de la landing de El Frejolito
    ├── logistica-*.png                  # 2 capturas del Asignador Heurístico de Redes
    ├── janken-*.png                     # 4 capturas de JANKEN — The Card Duel
    └── detectia-*.png                   # 4 capturas de DetectIA
```

### Decisiones técnicas de diseño:
1. **Sin dependencias de Node.js en tiempo de ejecución:** No requiere `node_modules` para funcionar en local ni en despliegue.
2. **Rutas relativas estrictas:** Todas las referencias a `assets/` y `CV/` emplean rutas relativas para garantizar compatibilidad simultánea en la raíz de Vercel y bajo el subdirectorio de GitHub Pages (`/Portafolio/`).
3. **Persistencia limpia:** El tema elegido se guarda en `localStorage.getItem("tema")` y aplica inmediatamente la clase en la etiqueta `<html>`, evitando parpadeos de color durante la carga.

---

## Instalación y uso

### 1. Clonar el repositorio
```bash
git clone https://github.com/TeVerde29/Portafolio.git
cd Portafolio
```

### 2. Ejecutar localmente
Al ser un proyecto estático sin build, se puede abrir directamente el archivo `index.html` en el navegador o servir con cualquier servidor web ligero:

```bash
# Con Python 3
python -m http.server 3000

# Con Node.js (opcional)
npx serve .
```

Abre en tu navegador `http://localhost:3000`.

### 3. Flujo de verificación de cambios
Antes de guardar o publicar modificaciones, verifica la sintaxis del script de cliente:
```bash
node --check app.js
```

---

## Requisitos del sistema

| Componente | Requisito mínimo |
|---|---|
| **Navegador Web** | Google Chrome 90+, Mozilla Firefox 88+, Microsoft Edge 90+, Safari 14+ |
| **Servidor Web** | Cualquier servidor HTTP de archivos estáticos (Vercel, GitHub Pages, Nginx, Apache, Python http.server) |
| **Herramientas de desarrollo** | Git 2.30+ y editor de texto plano (VS Code recomendado) |

---

## Flujo de desarrollo y estándares de código

- **Semántica HTML:** Encabezados jerárquicos estrictos (`h1` único en hero, `h2` en cabeceras de sección y `h3` en tarjetas de proyecto/experiencia).
- **Accesibilidad (a11y):** Atributos `aria-label` en botones con iconos sin texto visible, `role="dialog"` y `aria-modal="true"` en la galería emergente, y foco visible en todos los elementos interactivos.
- **Optimización de recursos:** Carga diferida (`loading="lazy"`) en todas las imágenes por debajo del pliegue inicial (*fold*).

---

## Licencia

Contenido personal, proyectos y documentación de **Pedro Giovanni Ricra Figueroa**. Código fuente disponible para propósitos de referencia académica y técnica.

---

**Pedro Giovanni Ricra Figueroa** — Estudiante de Ingeniería de Sistemas (VIII ciclo relativo, Universidad Nacional de Ucayali).  
- **GitHub:** [github.com/TeVerde29](https://github.com/TeVerde29)  
- **LinkedIn:** [linkedin.com/in/pedro-giovanni-ricra-figueroa-971a20433](http://www.linkedin.com/in/pedro-giovanni-ricra-figueroa-971a20433)  
- **Correo electrónico:** [pedro.ricra.figueroa@gmail.com](mailto:pedro.ricra.figueroa@gmail.com)  

---

Si este portafolio o sus proyectos te resultaron útiles, considera darle una estrella en GitHub.
