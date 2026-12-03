# kobotstudio

## 🇬🇧 English

### Project Summary
**KoboStudio** is an interactive web platform (packaged as a single self-contained HTML file, ready for GitHub Pages) built to learn, simulate, and program 6-axis collaborative robots (cobots) without vendor lock-in.

Users can start for free in **Learning Mode** or switch to **Pro Mode (pay-as-you-go credits)**, configure the cobot arm, TCP tool, and workpiece on the table, draw straight and curved paths over practice guides, validate collisions in real time, and export programs directly to native robot languages.

### Key Features
- **Project & Mode Entry Hub**: choose **Learning Mode (Free)** or **Pro Mode (Pay-as-you-go credits)**, start a **New project**, resume a **Saved project**, or **Import** external templates (`.json` / `.svg`).
- **Synchronized Dual Viewport (Front, Top & Split)**: inspect cobot motion in side elevation (`X-Z`) and top plan (`X-Y`) simultaneously.
- **Real-Time Cell & Workpiece Setup**: 5 cobot models (Generic, UR10e, FANUC CRX-10iA, ABB GoFa, KUKA LBR iisy), 4 TCP tools (2F-85 Gripper, Vacuum Cup, Welding Torch, Calibration Tip), and 3 workpiece shapes (Square, Round, Rectangular) with **X / Y** dragging and **60%–240%** scaling.
- **Sequential Contour Builder (`1. Prepare → 2. Draw → 3. Run`)**:
  - Background practice guides (*Rounded rect*, *Oval track*) or blank free-draw table.
  - Straight lines (`MoveL`) and 2-step midpoint curves (`MoveC`), with **↶ Undo** and **Close to P1**.
  - `.json` / `.svg` template import and export.
- **Visual Collision & Safety Zone Alerts**: live detection of table collision, scaled part collision, and safety-boundary exits.
- **Universal Post-Processor (`KoboIR → Native Code`)**: translates both Pick & Place cycles and drawn contours into **URScript (Universal Robots)**, **ABB RAPID**, **FANUC TP**, and **KUKA KRL**.
- **Teach Pendant Console (Pro Mode)**, **Guided Learning Paths**, instant **ES / EN** switching, and full **Dark Mode**.

### Educational Philosophy
Collaborative robotics should be accessible before anyone has to pay for expensive proprietary licenses:
1. **Free to learn**: students and instructors get unlimited practice in **Learning Mode** covering axes (`X`, `Y`, `Z`), TCP calibration (4-point vs 3-point), motion types (`MoveJ`, `MoveL`, `MoveC`), and safety.
2. **Fair pay-as-you-go Pro credits**: workshop users who need joint-level control, Teach Pendant operation, and real-robot export can buy small, affordable credit packs that never expire and **are only spent when used**.

### Tech Stack
- **HTML5** (zero-backend, single-file distribution).
- **Tailwind CSS** (responsive layout, semantic tokens, light/dark themes).
- **Interactive Real-Time SVG** (synchronized Front/Top kinematics, pointer dragging, wheel scaling, and linear/quadratic curve rendering).
- **Vanilla JavaScript (ES6+)** (state sync, ES/EN i18n, JSON/SVG import/export, and `KoboIR` post-processor).

### Feedback & Contact
Tried KoboStudio in a classroom, lab, or workshop? We'd love to hear from you:
- **Feedback email**: `kobotstudio.feedback@gmail.com`
- **Suggested subject**: `[KoboStudio Feedback] Classroom / Workshop test`
- **Helpful details to share**:
  1. Which cobot brand or model do you usually work with?
  2. What felt most intuitive, and was anything hard to find?
  3. Which feature would help you most in your lessons or workshop?
Universal Cobot Simulator
# KoboStudio — Plataforma Universal de Cobots (6-Ejes)

> **EagleCelest Core · Programa una vez · Simula en tiempo real · Exporta a cualquier marca**  
> *EagleCelest Core · Program once · Simulate in real time · Export to any brand*

---

## 🇪🇸 Español

### Resumen del proyecto
**KoboStudio** es una plataforma web interactiva (en un único archivo HTML autocontenido, ideal para publicar directamente en GitHub Pages) diseñada para aprender, simular y programar robots colaborativos (cobots) de 6 ejes sin depender de una sola marca comercial.

Permite empezar desde cero en **Modo Aprendizaje (Gratis)** o trabajar en **Modo Pro (Pago por uso mediante créditos)**, configurar el brazo, la herramienta TCP y la pieza sobre la mesa, trazar trayectorias rectas y curvas sobre guías de práctica, validar colisiones en tiempo real y exportar el programa al lenguaje nativo de los principales fabricantes.

### Características principales
- **Entrada unificada por proyecto y modalidad**: elige entre **Modo Aprendizaje (Gratis)** o **Modo Pro (Créditos por uso)**, crea un **Nuevo proyecto**, abre un **Proyecto guardado** o **Importa** plantillas externas (`.json` / `.svg`).
- **Doble vista sincronizada (Frontal, Superior y Dividida)**: observa el movimiento del brazo en alzado (`X-Z`) y en planta (`X-Y`) de forma simultánea y sin márgenes desperdiciados.
- **Celda y pieza configurables en tiempo real**: selecciona entre 5 modelos de cobot (Genérico, UR10e, FANUC CRX-10iA, ABB GoFa, KUKA LBR iisy), 4 herramientas TCP (Pinza 2F-85, Ventosa, Punta de soldadura, Calibración) y 3 formas de pieza (Cuadrada, Redonda, Rectangular) con arrastre en **X / Y** y escala de **60% a 240%**.
- **Constructor secuencial de contornos (`1. Preparar → 2. Trazar → 3. Probar`)**:
  - Guías de práctica en segundo plano (*Rectángulo curvo*, *Pista ovalada*) o lienzo libre vacío.
  - Trazado de rectas (`MoveL`) y curvas mediante punto intermedio (`MoveC` en 2 pasos), con botón **↶ Atrás** y **Cerrar en P1**.
  - Importación y exportación de plantillas en `.json` / `.svg`.
- **Avisos visuales de colisión y área segura**: detección en vivo de colisión con la mesa, colisión con el volumen escalado de la pieza y salida del área segura.
- **Post-procesador universal (`KoboIR → Código Nativo`)**: traduce tanto el ciclo Pick & Place como el contorno dibujado a **URScript (Universal Robots)**, **RAPID (ABB)**, **FANUC TP** y **KUKA KRL**.
- **Consola Teach Pendant (Modo Pro)**, **Rutas de aprendizaje guiadas**, idioma **ES / EN** y **Modo oscuro** completo.

### Filosofía educativa
La robótica colaborativa no debería quedar encerrada detrás de licencias costosas ni interfaces crípticas para quien está empezando:
1. **Acceso gratuito para aprender**: los estudiantes y centros formativos pueden practicar sin límite en **Modo Aprendizaje**, entendiendo ejes (`X`, `Y`, `Z`), calibración TCP (4 puntos vs 3 puntos), tipos de movimiento (`MoveJ`, `MoveL`, `MoveC`) y seguridad.
2. **Créditos flexibles en Modo Pro**: quien necesite funciones avanzadas de taller (control articular directo, mando táctil y exportación a robot real) puede usar paquetes pequeños y asequibles de créditos que no caducan y **solo se consumen cuando se utilizan**.

### Tecnologías empleadas
- **HTML5** (aplicación single-file autocontenida sin backend obligatorio).
- **Tailwind CSS** (diseño responsivo, tokens semánticos y tema claro/oscuro).
- **SVG interactivo en tiempo real** (cinemática 2D frontal/superior, arrastre con ratón/táctil, zoom con rueda y trazado Bézier/lineal).
- **JavaScript Vanilla (ES6+)** (estado sincronizado, internacionalización ES/EN, importación/exportación JSON/SVG y post-procesador `KoboIR`).

### Feedback y contacto
¿Has probado KoboStudio en clase, en tu taller o en un proyecto personal? Tu opinión nos ayuda muchísimo a decidir las próximas mejoras:
- **Correo de feedback**: `kobotstudio.feedback@gmail.com`
- **Asunto sugerido**: `[Feedback KoboStudio] Sugerencia / Prueba en aula o taller`
- **Qué nos ayuda saber**:
  1. ¿Qué marca o modelo de cobot utilizas habitualmente?
  2. ¿Qué te resultó más fácil y qué te costó encontrar?
  3. ¿Qué función echarías en falta para tus prácticas o tu taller?

---
