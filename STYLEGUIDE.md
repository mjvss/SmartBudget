# Style Guide – SmartBudget

Sistema de diseño y lineamientos visuales usados en la landing page de **SmartBudget**.

Este documento define los bloques visuales realmente presentes en el proyecto y funciona como referencia para mantener consistencia entre HTML, SCSS y Bootstrap 4.

---

## 1. Objetivo

- Mantener una identidad visual coherente en toda la landing.
- Documentar los bloques BEM que hoy existen en el código.
- Diferenciar claramente qué resuelve Bootstrap y qué resuelve el estilo propio del proyecto.

> Si un bloque o elemento aparece aquí, debe existir en `index.html` o en los parciales SCSS del proyecto.

---

## 2. Sistema de Bloques

### Hero

- Bloque: `.hero`
- Elementos documentados: `.hero__title`, `.hero__subtitle`, `.hero__cta`
- Uso: encabezado principal de la landing y llamada a la acción inicial.

### Feature Card

- Bloque: `.feature-card`
- Elementos documentados:
  - `.feature-card__media`
  - `.feature-card__image`
  - `.feature-card__body`
  - `.feature-card__title`
  - `.feature-card__text`
  - `.feature-card__social`
  - `.feature-card__social-label`
  - `.feature-card__social-buttons`
  - `.feature-card__social-btn`
  - `.feature-card__cta`
- Uso: presentar funcionalidades principales de SmartBudget.

### Plan

- Bloque: `.plan`
- Elementos documentados:
  - `.plan__badge`
  - `.plan__header`
  - `.plan__title`
  - `.plan__price`
  - `.plan__period`
  - `.plan__description`
  - `.plan__body`
  - `.plan__list`
  - `.plan__item`
  - `.plan__item--muted`
  - `.plan__cta`
- Modificador documentado: `.plan--premium`
- Uso: presentar los planes Básico y Premium.

### FAQ

- Bloque: `.faq`
- Elementos documentados en SCSS:
  - `.faq__item`
  - `.faq__header`
  - `.faq__button`
  - `.faq__body`
- Estado documentado: `.faq__button.collapsed` gestionado por Bootstrap.
- Uso: contenedor de la sección de preguntas frecuentes, apoyado por el accordion de Bootstrap 4.

### Footer

- Bloque: `.footer`
- Elementos documentados:
  - `.footer__container`
  - `.footer__content`
  - `.footer__text`
  - `.footer__brand`
  - `.footer__legal`
  - `.footer__link`
  - `.footer__separator`
- Uso: cierre institucional y enlaces legales.

---

## 3. Integración con Bootstrap 4

Bootstrap se usa para estructura y comportamiento base:

- `navbar`, `navbar-expand-md`, `collapse`, `navbar-toggler`
- `row`, `col-*`, `container`
- `card`, `card-body`, `card-header`
- `btn`, `btn-primary`, `btn-outline-primary`
- `modal`, `modal-dialog`, `modal-content`
- `accordion` y `collapse` en FAQ

La identidad visual del proyecto se construye encima con BEM y SCSS.

---

## 4. Tokens Visuales

### Paleta de colores

- Primario: `#42b883`
- Dark: `#35495e`
- Muted: `#6b7c8f`
- Warning: `#FF5555`
- Background soft: `#f9feff`
- Blanco: `#ffffff`
- Light green: `#E9F5F0`

### Tipografía

- Fuente principal: `"Helvetica Neue", Helvetica, Arial, sans-serif`
- Base: `16px`
- Escala presente en variables:
  - `2.5rem`, `2.25rem`, `2rem`, `1.5rem`, `1.25rem`, `1.125rem`, `1rem`, `0.875rem`, `0.75rem`, `0.65rem`

### Espaciado

- `0.5rem`
- `1rem`
- `1.5rem`

### Bordes y radios

- Radio pequeño: `6px`
- Radio medio: `8px`
- Radio grande: `16px`

---

## 5. Recursos Visuales

Los recursos gráficos referenciados en el proyecto se encuentran en `assets/images/`.

- Wireframe del componente card: `assets/images/card-wireframe.svg`
- Mockup del componente card: `assets/images/card-mockup.svg`
- Imágenes de funcionalidades: `assets/images/card1.png`, `card2.png`, `card3.png`
- Imagen de apoyo/modal: `assets/images/modal.png`
- Fondo hero: `assets/images/hero.png`

---

## 6. Regla de Mantenimiento

- No documentar bloques que no existan en `index.html` o en SCSS.
- Si se cambia una clase BEM en el código, este documento debe actualizarse en la misma pasada.
- Si un componente depende de Bootstrap para su estructura, eso debe indicarse explícitamente en la documentación.
