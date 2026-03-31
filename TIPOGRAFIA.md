# 📝 Sistema de Escala Tipográfica – SmartBudget

**Definido en:** `scss/abstracts/_variables.scss`

## Escala Modular Profesional

### Jerarquía de Títulos

| Variable | Tamaño | px | Descripción | Uso |
|----------|--------|----|-|-----------|
| `$font-size-h1` | 2.5rem | 40px | Títulos principales | Hero title |
| `$font-size-h1-lg` | 2.25rem | 36px | Títulos grandes especiales | Precios destacados |
| `$font-size-h2` | 2rem | 32px | Subtítulos grandes | Secciones principales |
| `$font-size-h3` | 1.5rem | 24px | Subsecciones principal | Títulos de sección |
| `$font-size-h4` | 1.25rem | 20px | Subsubsecciones | Subtítulos de card |
| `$font-size-h4-lg` | 1.375rem | 22px | Subtítulos medianos | Plan names |
| `$font-size-h5` | 1.125rem | 18px | Énfasis de texto | Subtitle hero |

### Cuerpo y Texto

| Variable | Tamaño | px | Descripción | Uso |
|----------|--------|----|-|-----------|
| `$font-size-h6` | 1rem | 16px | Pequeños títulos | - |
| `$font-size-body` | 1rem | 16px | Párrafos normales | navegación, CTA |
| `$font-size-small` | 0.875rem | 14px | Texto pequeño | Footer, descripción |
| `$font-size-xs` | 0.75rem | 12px | Caption/meta | Badges, labels |
| `$font-size-tiny` | 0.65rem | 10px | Badges muy pequeños | Plan badge |

---

## Archivos Actualizados

✅ **scss/abstracts/_variables.scss**
- Escala tipográfica centralizada (12 variables)

✅ **scss/pages/_landing.scss**
- Hero section (title, subtitle, CTA)
- Como-funciona section (title)
- Plans section (title)
- Plan cards (name, price, description, features, CTA)

✅ **scss/layout/_header.scss**
- Navbar brand (logo text)
- Nav links

✅ **scss/layout/_footer.scss**
- Footer content
- Legal links

✅ **scss/components/_card.scss**
- Feature card title
- Feature card text
- Social labels y buttons
- CTA buttons

---

## Características del Sistema

✨ **Escala Modular Profesional**
- Proporciones equilibradas entre tamaños
- Basada en tipografía web estándar

🎯 **Consistencia**
- Todos los elementos usan variables
- Facilita cambios globales

📱 **Responsive**
- Escalado automático en breakpoints
- Legibilidad en todos los dispositivos

🔧 **Mantenibilidad**
- Centro único de control en `_variables.scss`
- Fácil de auditar y modificar

---

## Ejemplo de Uso

```scss
// Cualquier elemento que necesite tipografía
.mi-componente {
  h1 { font-size: $font-size-h1; }
  h2 { font-size: $font-size-h2; }
  p { font-size: $font-size-body; }
  small { font-size: $font-size-small; }
}
```

---

## Responsive Breakpoints Asociados

Ver `scss/abstracts/_mixins.scss` para el mixin `respond-to()`:

```scss
@include respond-to(md) {
  font-size: $font-size-h2; // Activado en tablet/desktop
}
```

---

**Última actualización:** 2026-03-31
