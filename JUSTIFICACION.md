# Justificación Metodológica — SmartBudget

**Proyecto:** SmartBudget — Landing Page de Finanzas Personales  
**Módulo:** 3 — Desarrollo de la Interfaz de Usuario Web  
**Alumna:** María José Valcárcel Saavedra  
**Metodología elegida:** BEM (Block, Element, Modifier)

---

## ¿Por qué BEM?

Para este proyecto elegí BEM como metodología de organización CSS porque ofrece tres ventajas que se alinean directamente con los requerimientos del bootcamp y la naturaleza del proyecto SmartBudget.

En primer lugar, BEM proporciona una convención de nombres autoexplicativa. Cada clase CSS comunica inmediatamente a qué bloque pertenece, qué elemento es dentro de ese bloque, y si tiene alguna variante. Por ejemplo, `.plan--premium` deja claro que es una tarjeta de precios con una variante visual destacada. Esto es particularmente útil en un proyecto como SmartBudget donde conviven componentes del framework Bootstrap con estilos propios, y una convención clara evita ambigüedades y conflictos.

En segundo lugar, BEM facilita la escalabilidad del proyecto. La consigna indica que SmartBudget debe tener "potencial de ser escalada a una aplicación completa", y la estructura modular de BEM permite agregar nuevos componentes sin riesgo de colisión de estilos. Cada bloque funciona como una unidad independiente que puede moverse, duplicarse o eliminarse sin afectar al resto del sistema.

En tercer lugar, BEM se integra naturalmente con la estructura 7-1 de SASS que utilicé en el proyecto. Los archivos parciales de SASS se organizan por responsabilidades (`_header.scss`, `_footer.scss`, `_card.scss`, `_landing.scss`), y dentro de cada archivo la nomenclatura BEM mantiene la coherencia entre HTML y CSS.

## Estructura de nomenclatura aplicada

La convención que seguí es la estándar de BEM, donde los bloques se nombran con una palabra descriptiva (`.hero`, `.feature-card`, `.plan`, `.faq`, `.footer`), los elementos se separan con doble guión bajo (`__`) y los modificadores con doble guión medio (`--`).

Ejemplos concretos del proyecto:

- `.hero__title` — Título principal del banner de bienvenida
- `.hero__cta` — Botón de llamada a la acción
- `.feature-card__title` — Título de una funcionalidad destacada
- `.feature-card__cta` — Botón de acción dentro de una card de funcionalidad
- `.plan__price` — Precio principal del plan
- `.plan--premium` — Variante destacada del plan premium
- `.faq` — Bloque contenedor de la sección de preguntas frecuentes
- `.footer__link` — Enlace legal del pie de página

## Integración con SASS y Bootstrap 4

BEM coexiste con Bootstrap 4 de forma complementaria. Bootstrap se encarga del sistema de grid, componentes base (navbar, cards, accordion, modals, buttons) y utilidades de espaciado, mientras que BEM organiza los estilos personalizados del proyecto. Esto evita sobreescrituras innecesarias de Bootstrap y mantiene una separación clara entre estilos del framework y estilos propios.

La estructura SASS sigue el patrón 7-1 adaptado al alcance del proyecto:

```
sass/
├── abstracts/
│   ├── _variables.scss
│   └── _mixins.scss
├── base/
│   └── _reset.scss
├── components/
│   └── _card.scss
├── layout/
│   ├── _header.scss
│   └── _footer.scss
├── pages/
│   └── _landing.scss
├── vendors/
│   └── _bootstrap-overrides.scss
└── main.scss
```

## Decisiones Semánticas en HTML5

Además de la metodología CSS, SmartBudget utiliza HTML5 semántico para estructurar el contenido. Esta decisión se alinea con los estándares modernos y proporciona múltiples beneficios:

**Elementos semánticos utilizados:**
- `<header>` — Encabezado principal con navegación (navbar)
- `<nav>` — Sección de navegación dentro del header
- `<main>` — Contenido principal de la página
- `<section>` — Agrupa contenido temático (hero, plans, FAQ)
- `<article>` — Componentes independientes reutilizables (feature-cards)
- `<footer>` — Pie de página con información legal

**Justificación de esta aproximación:**

1. **Accesibilidad mejorada:** Los lectores de pantalla interpretan correctamente la estructura del documento, permitiendo que usuarios con discapacidad visual naveguen y comprendan el contenido eficientemente.

2. **SEO y motores de búsqueda:** Los buscadores indexan mejor cuando el HTML refleja la intención semántica del contenido. `<header>`, `<main>` y `<footer>` son señales que Google y otros motores reconocen.

3. **Mantenibilidad:** El código HTML se lee como narrativa clara: "esto es el encabezado, esto es la navegación, esto es el contenido principal". Reduce dependencia de convenciones de nombres en atributos.

4. **Complemento a BEM:** La semántica HTML proporciona la **estructura general** (qué es qué), mientras que BEM en CSS proporciona la **organización de estilos** (cómo se ve). Juntos forman un sistema coherente:
   - HTML `<section class="plans">` → dice semánticamente "esto es una sección de planes"
   - CSS `.plans` con BEM → dice estructuralmente cómo están organizados los elementos

**Ejemplo integrado:**
```html
<!-- HTML5 semántico -->
<main>
  <section class="plans">
    <article class="plan plan--premium">
      <h3 class="plan__title">Premium</h3>
    </article>
  </section>
</main>
```
```scss
// BEM en SCSS
.plans {
  // estilos de contenedor
}
.plan {
  // estilos base del plan
  
  &__title {
    // estilos del título
  }
  
  &--premium {
    // variante premium
  }
}
```

Esta combinación respeta el propósito de cada tecnología: HTML describe **qué es**, CSS describe **cómo se ve**.

## Comparativa con otras metodologías

OOCSS promueve la separación entre estructura y skin, lo cual es útil para proyectos muy grandes con muchos componentes visuales similares, pero genera clases menos descriptivas que BEM. SMACSS ofrece una categorización más granular (base, layout, module, state, theme), pero su complejidad adicional no se justifica para el alcance actual de SmartBudget. BEM ofrece el mejor balance entre claridad, simplicidad y escalabilidad para este proyecto.

## Conclusión

BEM resultó ser la elección correcta para SmartBudget. La nomenclatura clara facilitó el trabajo de integrar Bootstrap 4 sin conflictos, la modularidad permitió diferenciar componentes propios como `feature-card`, `plan` y `faq`, y la estructura predecible del código hace que cualquier desarrollador pueda entender y mantener el proyecto. Para una futura versión completa de la aplicación, esta base permitiría escalar sin necesidad de refactorizar la arquitectura CSS.
