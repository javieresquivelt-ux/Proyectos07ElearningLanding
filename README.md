# Proyecto 06 — E-Learning Landing Page

Proyecto de práctica de desarrollo frontend. Landing page responsiva para una plataforma de cursos online, construida con **Vite** y **SCSS** bajo la arquitectura **7-1**.

---

## 🎯 Objetivos

Conceptos practicados en este proyecto:

- **Arquitectura SCSS 7-1** — organización modular de estilos en 7 carpetas con un único punto de entrada.
- **Sintaxis moderna de Sass** — uso de `@use` y `@forward` en lugar de `@import` (deprecated).
- **Metodología BEM** — nomenclatura de clases: `.bloque__elemento--modificador`.
- **Diseño Mobile-First** — estilos base para móvil, escalando con `@media` hacia pantallas más grandes.
- **Posicionamiento CSS avanzado** — uso de `position: relative` en el padre y `position: absolute` en hijos para tarjetas flotantes sobre la imagen hero.
- **Imágenes Responsivas Semánticas** — uso del elemento `<picture>` para manejar eficientemente los cambios de imagen hero en diferentes breakpoints, manteniendo un flujo DOM estable.
- **Gradientes CSS** — aplicados en botones, fondos de sección e iconos como imagen de fondo (`background-image`).
- **Mixins reutilizables** — para breakpoints, reset de listas, estilos de botones y variantes de CTA.
- **Variables SCSS** — sistema de tokens de diseño centralizado (colores, fuentes, breakpoints).

---

## 📁 Estructura de archivos

```
dev_proyecto06/
│
├── index.html                  # Punto de entrada HTML del sitio
├── vite.config.js              # Configuración de Vite (base: './')
├── package.json                # Dependencias y scripts del proyecto
├── package-lock.json           # Lock de versiones de dependencias
├── .gitignore                  # Archivos excluidos del control de versiones
│
├── public/                     # Activos estáticos servidos directamente
│   ├── favicon.svg             # Ícono de pestaña del navegador
│   └── icons.svg               # Sprite SVG de íconos generales
│
└── src/                        # Código fuente del proyecto
    │
    ├── main.js                 # Punto de entrada JS (importa el SCSS principal)
    │
    ├── assets/                 # Recursos estáticos referenciados desde el código
    │   ├── icons/              # Íconos SVG de las tarjetas de cursos
    │   │   ├── icon-run.svg            # Ícono sección Animation
    │   │   ├── icon-design.svg         # Ícono sección Design
    │   │   ├── icon-photography.svg    # Ícono sección Photography
    │   │   ├── icon-crypto.svg         # Ícono sección Crypto
    │   │   └── icon-business.svg       # Ícono sección Business
    │   │
    │   └── img/                # Imágenes del sitio
    │       ├── elearning-logo.svg          # Logo principal (header, modo claro)
    │       ├── elearning-logo-negative.svg # Logo negativo (footer, modo oscuro)
    │       ├── hero-img-mobile.png         # Imagen hero para vista móvil (en el DOM)
    │       └── hero-img.png                # Imagen hero para tablet+ (background-image en body)
    │
    └── scss/                   # Sistema de estilos SCSS — Arquitectura 7-1
        │
        ├── main.scss           # Punto de entrada SCSS — importa todas las capas
        ├── _settings.scss      # Configuraciones globales de Sass
        │
        ├── abstracts/          # Herramientas y helpers — no generan CSS por sí solos
        │   ├── _index.scss         # Reexporta variables y mixins con @forward
        │   ├── _variables.scss     # Tokens: colores, fuentes, breakpoints
        │   ├── _mixins.scss        # Mixins: breakpoints, botones, reset-list
        │   ├── _functions.scss     # (Reservado) Funciones Sass personalizadas
        │   └── _placeholders.scss  # (Reservado) Placeholders con %
        │
        ├── base/               # Estilos base y reset global
        │   ├── _index.scss         # Reexporta archivos base con @forward
        │   ├── _reset.scss         # Reset universal: margin, padding, box-sizing
        │   ├── _global.scss        # Estilos globales: font-family en body
        │   ├── _animations.scss    # (Reservado) Keyframes y animaciones
        │   └── _typography.scss    # (Reservado) Escala tipográfica global
        │
        ├── components/         # Componentes visuales reutilizables
        │   ├── _index.scss         # Reexporta componentes con @forward
        │   ├── _buttons.scss       # Clases de botones (.button, variantes)
        │   ├── _hero.scss          # Sección hero: título, imagen, tarjetas numéricas
        │   └── _activities.scss    # Sección de cursos: cards con icono flotante
        │
        ├── layout/             # Estructura macro de la página
        │   ├── _index.scss         # Reexporta archivos layout con @forward
        │   ├── _container.scss     # Padding horizontal del contenedor genérico
        │   ├── _header.scss        # Header: flex logo + nav, espaciado
        │   ├── _main.scss          # Elemento <main> (reservado)
        │   ├── _footer.scss        # Footer: flex logo + botón, fondo oscuro
        │   ├── _body.scss          # Body: background-image hero en tablet+
        │   ├── _navbar.scss        # (Reservado) Navegación principal
        │   ├── _grid.scss          # (Reservado) Sistema de grillas
        │   ├── _forms.scss         # (Reservado) Formularios
        │   └── _sidebar.scss       # (Reservado) Panel lateral
        │
        ├── pages/              # Estilos específicos por página
        │   ├── _index.scss         # Reexporta páginas con @forward
        │   └── _home.scss          # (Reservado) Estilos exclusivos del home
        │
        ├── themes/             # (Reservado) Temas visuales (light/dark)
        └── vendors/            # (Reservado) Overrides de librerías externas
```

---

## 🖥️ Secciones del sitio

| Sección | Descripción |
|---|---|
| **Header** | Barra superior con logo y botón "Get Started". Layout `flex` con `space-between`. Botón de fondo `$black` con hover a `$blue2`. |
| **Hero** | Propuesta de valor con título, subtítulo y CTA degradado. Utiliza el elemento semántico `<picture>` y `<source>` para cambiar fluidamente de la versión móvil a la de escritorio, manteniendo un contenedor estable en el DOM. Dos tarjetas numéricas flotantes (`position: absolute`) se anclan de manera segura sobre la imagen. |
| **Activities** | Lista de 5 cursos en cards blancas con ícono circular flotante sobre el borde superior (`position: absolute`, `top: -25px`). Cabecera con gradiente `$grad-pink-org` y fondo de sección `#FFF → #F0F1FF`. |
| **Footer** | Barra oscura (`$black`) con logo negativo y botón de gradiente azul (`$grad-pink-blu`). Mismo layout `flex` que el header. |
---

## 🛠️ Tecnologías

| Tecnología | Versión | Rol |
|---|---|---|
| **Vite** | ^8.0.10 | Bundler y servidor de desarrollo |
| **Sass** | ^1.99.0 | Preprocesador CSS |
| **Plus Jakarta Sans** | — | Tipografía principal (Google Fonts) |
| **HTML5** | — | Estructura semántica del sitio |
| **BEM** | — | Metodología de nomenclatura CSS |

---

## ⚙️ Instalación y uso

**Requisitos previos**: Node.js instalado.

```bash
# 1. Clonar el repositorio
git clone <url-del-repositorio>

# 2. Entrar al directorio del proyecto
cd dev_proyecto06

# 3. Instalar dependencias
npm install

# 4. Iniciar servidor de desarrollo
npm run dev
```

El servidor quedará disponible en `http://localhost:5173` (puerto por defecto de Vite).

```bash
# Generar build de producción
npm run build

# Previsualizar el build generado
npm run preview
```

---

## 🚀 Despliegue en GitHub Pages

El proyecto está configurado para generar una carpeta `dist/` al ejecutar el script de build. Esta carpeta contiene el proyecto minificado y optimizado listo para producción. 

Se ha modificado el script de compilación para que automáticamente copie este archivo `README.md` hacia el directorio `/dist`. De este modo, puedes inicializar un repositorio Git directamente dentro de `/dist`, hacer un commit y subir (push) esa rama hacia un repositorio en GitHub para activar **GitHub Pages** u otro servicio de alojamiento estático.

```bash
# 1. Compilar el proyecto (crea la carpeta /dist e incluye el README.md)
npm run build

# 2. Navegar a dist e iniciar git
cd dist
git init
git add .
git commit -m "Deploy production build"

# 3. Subir a tu repositorio
git branch -M main
git remote add origin <url-de-tu-repositorio-github>
git push -u origin main
```

---

## 🎨 Paleta de colores

| Variable SCSS | Valor HEX | Propósito |
|---|---|---|
| `$black` | `#13183F` | Texto principal, fondo footer, botón base |
| `$grey` | `#83869A` | Subtítulos, descripciones, etiquetas secundarias |
| `$white` | `#FFFFFF` | Fondos de tarjetas, texto sobre fondos oscuros |
| `$pink` | `#F74780` | Links CTA tipo texto ("Get Started") |
| `$pink2` | `#FFA7C3` | Rosa claro (reservado) |
| `$blue` | `#666CA3` | Azul secundario / hover de botón base |
| `$orange` | `#FF6F48` | Inicio del gradiente principal |
| `$magenta` | `#F02AA6` | Final del gradiente principal |
| `$grad-pink-org` | `$orange → $magenta` (180°) | Botón hero, header activities, íconos |
| `$grad-pink-blu` | `$blue → $magenta` (180°) | Botón footer |

---

## 🔤 Tipografía

**Familia principal**: `Plus Jakarta Sans` — importada desde Google Fonts.

| Elemento | Tamaño | Peso | Line-height |
|---|---|---|---|
| Título hero (`.hero__title`) | `40px` | `700` | `51px` |
| Número hero (`.hero__number`) | `32px` | `700` | — |
| Etiqueta número hero | `14px` | normal | — |
| Título de curso (`.activities__item-title`) | `20px` | normal | — |
| Descripción de curso | `16px` | `300` | `24px` |
| Link CTA (`.button--link`) | `18px` | `700` | — |
| Botones (`.button`, variantes) | heredado | `bold` | — |

Pesos importados desde Google Fonts: **300** (light), **500** (medium), **700** (bold), **800** (extra-bold).

---

## 💡 Aprendizajes clave

### 1. Separación de responsabilidades layout vs. componente
La arquitectura 7-1 forzó a distinguir entre *dónde vive* un elemento (layout) y *cómo se ve* (componente). Por ejemplo, el margen del botón en el header se gestiona en `_header.scss` y no en `_buttons.scss`, manteniendo los componentes independientes de su contexto.

### 2. Posicionamiento absoluto para elementos flotantes
Las tarjetas de estadísticas (`.hero__number`) y los íconos de las cards (`.activities__item-icon`) utilizan `position: absolute` respecto a un padre con `position: relative`. Esta técnica permite superponer elementos sobre los bordes de sus contenedores sin afectar el flujo normal del documento.

### 3. Estrategia de imagen hero responsiva y semántica con `<picture>`
Originalmente la imagen pasaba a ser un `background-image` en el body para tabletas y escritorio, lo que causaba inconsistencias en el anclaje de las tarjetas flotantes (`position: absolute`). Se solucionó usando el elemento semántico `<picture>` junto a `<source media="(min-width: 768px)">`. Esto mantiene un flujo de DOM estable en todos los breakpoints, garantizando que las tarjetas se alineen perfectamente sin comportamientos inesperados, y mejorando la accesibilidad web.

### 4. Mixins como sistema de diseño
Los mixins de botones y breakpoints actúan como una capa de abstracción que garantiza consistencia visual. Cualquier cambio en el estilo base de un botón o en un punto de ruptura se propaga automáticamente a todos sus usos.

### 5. `@use` y `@forward` vs. `@import`
La sintaxis moderna de Sass evita colisiones de nombres mediante namespacing explícito (`as mx`, `as var`) y garantiza que cada archivo se compile una sola vez, a diferencia del antiguo `@import` que podía generar duplicados de CSS.

---

> Proyecto desarrollado como práctica de frontend con foco en arquitectura SCSS escalable y diseño responsivo mobile-first.
