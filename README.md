<div align="center">

# Arquitectura de Aplicaciones Móviles

**Sitio web interactivo con dos áreas: Arquitectura de Aplicaciones Móviles I y Arquitectura de Aplicaciones Móviles II.**

Docente: Ingeniero de Software Andrés Felipe Osorio Quintero

[Visita mis cursos completos en YouTube](https://www.youtube.com/@TecnicosUdeCaldas)

</div>

---

## Descripción

Página web dinámica y responsive con dos botones principales, uno por área. El área I usa una paleta naranja y el área II una paleta azul claro, ambas sobre fondo blanco. Cada área muestra sus módulos como botones desplegables. Cada tema incluye una explicación, cómo se aplica y por qué seguirá siendo importante hacia el futuro, y varios temas traen ejemplos interactivos.

## Arquitectura de Aplicaciones Móviles I

| N.º | Módulo | Ejemplos interactivos |
|---|---|---|
| 1 | Introducción a la Arquitectura de Aplicaciones Móviles | Comparador de MVC y MVVM |
| 2 | Integración de Servicios en Aplicaciones Móviles | Simulador de respuestas del servidor, lista de seguridad |
| 3 | Adaptabilidad Multiplataforma en Aplicaciones Móviles | Comparador de tecnologías, simulador de dispositivos |
| 4 | Proyecto Final de Arquitectura de Aplicaciones Móviles I | Rúbrica de autoevaluación |

## Arquitectura de Aplicaciones Móviles II

| N.º | Módulo | Ejemplos interactivos |
|---|---|---|
| 1 | Organización avanzada de proyectos móviles | Comparador de MVC y MVVM, estructuras de carpetas |
| 2 | Manejo de estado en aplicaciones móviles | Estado local y global, código por tecnología, estados de carga, éxito y error |
| 3 | Manejo de datos y persistencia en aplicaciones móviles | Validador de formularios, sincronización sin conexión |
| 4 | Integración de funcionalidades móviles de uso frecuente | Navegación con pila de pantallas, generador de tokens JWT |
| 5 | Optimización básica y preparación para despliegue | Clasificador de almacenamiento seguro, lista de publicación |

## Tecnologías utilizadas

Proyecto construido con **HTML5**, **CSS3** y **JavaScript** puro, sin librerías ni frameworks.

### HTML

| Elemento | Uso |
|---|---|
| `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>` | Estructura base del documento |
| `<meta charset>` y `<meta name="viewport">` | Codificación y diseño responsive |
| `<title>`, `<link>`, `<script src>` | Título, hoja de estilos, fuentes y script |
| `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` | Etiquetas semánticas |
| `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<p>`, `<span>`, `<b>`, `<small>`, `<pre>`, `<ol>`, `<ul>`, `<li>` | Títulos, texto, código y listas |
| `<a>`, `<button>`, `<input>`, `<select>`, `<label>`, `<output>` | Enlaces, botones y controles de formulario |
| `<canvas>` | Fondo animado de la cabecera |
| Atributos `aria-expanded`, `aria-pressed`, `aria-controls`, `aria-label`, `aria-live`, `aria-hidden` | Accesibilidad |
| Atributos `data-*`, `id`, `class`, `type`, `min`, `max`, `target`, `rel` | Datos personalizados, identificación y enlaces |

### CSS

- **Selectores:** de elemento, de clase, de id, de atributo (`[aria-expanded=true]`, `body[data-c="2"]`), descendiente, hijo y `:not()`, y pseudoclases como `:hover`, `:focus-visible` y `:first-child`.
- **Pseudoelementos:** `::before` y `::after` para fondos y efectos de foco.
- **Variables personalizadas** en `:root` (`--bg`, `--ink`, `--a`, `--b`, `--d`, `--soft`, `--line`), redefinidas por área para cambiar la paleta de naranja a azul, y usadas con `var()`.
- **Diseño:** Flexbox, CSS Grid (`repeat`, `auto-fill`, `minmax`), `position` (`sticky`, `relative`, `absolute`) y `overflow`.
- **Responsive:** `@media (max-width)` y la función `clamp()` para tamaños de texto.
- **Efectos:** `transition`, `transform`, `linear-gradient`, `radial-gradient`, `color-mix()`, `backdrop-filter`, `box-shadow`, `border-radius`, texto con degradado (`background-clip: text`), animaciones con `@keyframes` y `grid-template-rows` animado para el despliegue.
- **Accesibilidad:** `@media (prefers-reduced-motion)` y `accent-color` en controles.
- **Fuentes:** Google Fonts con tipografías alternativas.

### JavaScript

- **Variables y constantes:** `const` y `let`.
- **Estructuras de datos:** objetos y arreglos anidados en la constante `C` (áreas, módulos y temas) y un objeto `DEMOS` con una función por cada ejemplo interactivo.
- **Funciones:** funciones flecha y funciones declaradas.
- **Cadenas:** plantillas literales (template literals) y expresiones regulares.
- **Arreglos:** `map`, `forEach`, `filter`, `reduce`, `sort`, `join`, `includes`, `push`, `pop`, `Array.from`.
- **DOM:** `getElementById`, `querySelector`, `querySelectorAll`, `closest`, `classList.toggle`, `dataset`, `setAttribute`, `innerHTML`, `textContent`, `style.setProperty` y `scrollIntoView`.
- **Eventos:** `addEventListener` (`click`, `input`, `change`, `mousemove`, `resize`) con delegación de eventos.
- **Observadores:** `IntersectionObserver` para revelar elementos al aparecer en pantalla.
- **Canvas API:** `getContext("2d")`, `clearRect`, `arc`, `moveTo`, `lineTo` y `requestAnimationFrame`.
- **Tiempo y codificación:** `setTimeout`, `setInterval`, `Date.now`, `btoa`, `encodeURIComponent` y `JSON.stringify`, usados en los simuladores de red, sincronización y tokens.
- **Otros:** `Math.hypot`, `Math.round`, `matchMedia` y una función `esc` que escapa caracteres especiales antes de insertar texto.

## Estructura

```text
arquitectura-apps-moviles/
├── index.html     Estructura de la página
├── styles.css     Estilos, variables, temas por área y diseño responsive
├── script.js      Contenido de los cursos y ejemplos interactivos
└── README.md      Documentación
```

## Editar el contenido

El texto está en la constante `C` de `script.js`. Cada tema tiene esta forma, y el último valor, opcional, es el nombre de un ejemplo interactivo definido en `DEMOS`:

```js
L("Nombre del tema", "Qué es", "Cómo se aplica", "Por qué importa hacia el futuro", "nombreDelEjemplo")
```

---

<div align="center">

*Una buena arquitectura es la que permite cambiar sin miedo.*

</div>
