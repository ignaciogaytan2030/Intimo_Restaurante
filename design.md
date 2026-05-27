# Design Guidelines — Íntimo Restaurante

> Este archivo es tu tablero de diseño. Pega aquí las indicaciones de Google Stitch, paleta de colores, tipografías y cualquier referencia visual que quieras transmitir. Claude leerá este archivo cada vez que hagas cambios.

---

## Identidad visual actual (base de partida)

La web actual usa este sistema de diseño. Modifícalo si quieres algo diferente:

### Paleta de colores

| Nombre       | Hex       | Uso                                    |
|--------------|-----------|----------------------------------------|
| Negro base   | `#0a0a0a` | Fondo principal                        |
| Oscuro       | `#111111` | Fondo de secciones alternas            |
| Oscuro 2     | `#1a1a1a` | Footer                                 |
| Oro          | `#c8a96e` | Acentos, precios, etiquetas, botones   |
| Oro claro    | `#e8c98e` | Hover, destacados                      |
| Crema        | `#f0ebe0` | Texto principal                        |
| Crema tenue  | `rgba(240,235,224,0.65)` | Texto secundario, descripciones |

### Tipografías

| Familia                | Uso                        | Peso       |
|------------------------|----------------------------|------------|
| Cormorant Garamond     | Títulos, nombres de platos | 300, 400, itálica |
| Montserrat             | Cuerpo, navegación, labels | 300, 400, 500 |

### Estilo general

- **Mood**: Íntimo, cálido, lujoso, minimalista
- **Espaciado**: Generoso — mucho aire entre secciones
- **Animaciones**: Fade-in suave al hacer scroll, zoom sutil en imágenes al hover
- **Bordes**: Líneas finas en dorado, nunca bordes gruesos
- **Botones**: Sin relleno por defecto, se llenan de dorado al hover (efecto slide)

---

## 🎨 Espacio para Google Stitch

<!-- Pega aquí tus indicaciones de diseño de Google Stitch -->
<!-- Ejemplo: paleta generada, tipografías sugeridas, mood board, etc. -->

```
---
name: Íntimo Industrial Noir
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#cfc4c5'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#988e90'
  outline-variant: '#4c4546'
  surface-tint: '#c6c6c6'
  primary: '#c6c6c6'
  on-primary: '#303030'
  primary-container: '#000000'
  on-primary-container: '#757575'
  inverse-primary: '#5e5e5e'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#ffb2b7'
  on-tertiary: '#67001c'
  tertiary-container: '#000000'
  on-tertiary-container: '#c64b5c'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#ffdadb'
  tertiary-fixed-dim: '#ffb2b7'
  on-tertiary-fixed: '#40000e'
  on-tertiary-fixed-variant: '#881b30'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Bodoni Moda
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Bodoni Moda
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.15em
  headline-lg-mobile:
    fontFamily: Bodoni Moda
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
spacing:
  base: 8px
  container-margin: 40px
  gutter: 24px
  structural-line: 1px
---

## Brand & Style

The design system is rooted in the concept of **Modern Industrial Luxury**. It evokes the atmosphere of an exclusive, subterranean chef’s table—intimate, structured, and unapologetically bold. The target audience values architectural precision and the tension between raw materials and refined service.

The aesthetic blends **Minimalism** with **Modern Industrial** influences. It utilizes a dark, monochromatic foundation to allow high-contrast typography and strategic "lighting" to guide the user's focus. The emotional response should be one of sophisticated mystery, warmth within darkness, and absolute structural clarity.

## Colors

The palette is dominated by **Deep Black (#000000)** and **Charcoal Grey (#1A1A1A)**, creating a heavy, structural base. 

- **Primary & Secondary:** Used for the deepest background layers and structural containers respectively.
- **Brick Red (#C04657):** Reserved for surgical precision. It should be used for status indicators, active menu states, or singular decorative lines, nodding to the utilitarian elegance of chef uniforms.
- **Amber Glow (#FFB347):** This is the "lighting" of the UI. It is applied as subtle linear gradients (top-down), soft backlighting behind key cards, or a 1px "inner glow" on primary actions to simulate warm, copper-toned overhead lamps.
- **Text:** Off-White (#E5E5E5) provides high legibility without the harshness of pure white against black.

## Typography

The typography strategy relies on the tension between the high-fashion serif and the architectural sans-serif.

- **Headlines:** Bodoni Moda is used in bold weights with tight tracking. It should feel massive and editorial, reminiscent of a premium physical menu or an architectural blueprint title.
- **Body & Labels:** Hanken Grotesk provides a clean, neutral balance. Labels are always presented in uppercase with generous letter spacing to reinforce the industrial, "stamped" aesthetic.
- **Hierarchy:** Use large scale differences to create drama. A single "Display" headline can dominate a section, supported by small, precise labels.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy inspired by architectural floor plans. 

- **Grid:** A 12-column grid for desktop with 24px gutters. Every element must align to the grid edges—no "floating" or soft-aligned content.
- **Structural Divisions:** Use 1px solid lines in Charcoal Grey or very subtle Brick Red to separate sections, replacing traditional whitespace-based separation with physical, boxed divisions.
- **Responsive Behavior:** On mobile, the container margin reduces to 20px, and the grid collapses to a single column, maintaining the 1px structural borders between all stacked elements.

## Elevation & Depth

This design system rejects traditional shadows in favor of **Tonal Layering** and **Luminous Accents**.

- **Surface Tiers:** Background is pure Black (#000000). Secondary containers (cards, sidebars) are Charcoal Grey (#1A1A1A).
- **The "Glow":** Depth is created via "backlighting." Instead of a drop shadow, use a soft, 40px blur radial gradient of Amber Glow (#FFB347) at 10-15% opacity behind primary cards or buttons to make them feel as if they are resting on a backlit glass surface.
- **Outlines:** Use 1px low-contrast outlines in Charcoal Grey to define shapes. For "active" or "hovered" states, the outline should transition to Brick Red or include a faint Amber outer glow.

## Shapes

The shape language is strictly **Sharp**. 

- **Corners:** Every UI element—buttons, cards, inputs, images—must have 0px border radius. This reinforces the industrial, brutalist, and architectural nature of the design.
- **Icons:** Use thin-stroke, geometric icons with sharp terminals. Avoid rounded icon sets.

## Components

- **Buttons:** Primary buttons are solid Black with a 1px Brick Red border and Amber Glow text. Secondary buttons are transparent with a 1px Charcoal border. All are strictly rectangular.
- **Input Fields:** Bottom-border only (1px Charcoal), moving to Brick Red on focus. Use Hanken Grotesk for input text and uppercase labels above the field.
- **Cards:** No shadows. Defined by 1px Charcoal borders. Featured cards may utilize an Amber Glow "inner-top" border (1px) to simulate a light source from above.
- **Lists:** Separated by 1px horizontal lines. High-contrast hover states where the background shifts slightly from Black to Charcoal.
- **Chips/Badges:** Small, rectangular boxes with high letter-spacing uppercase text. Use Brick Red background for urgent status and Charcoal for neutral metadata.
- **Interactive Lighting:** Hovering over a primary navigation element should trigger a faint "copper flare" (Amber Glow) effect beneath the text.
```

---

## Secciones de la web y su intención

| Sección      | Intención emocional                              |
|--------------|--------------------------------------------------|
| Hero (vídeo) | Impacto inmediato — "esto es diferente"          |
| Filosofía    | Conexión emocional con la marca                  |
| Carta        | Claridad y elegancia — los platos hablan solos   |
| Chefs        | Humanizar el restaurante — hay personas detrás   |
| Galería      | Despertar el apetito visualmente                 |
| Reservas     | Acción directa — fricción cero para reservar     |

---

## Notas pendientes

- [ ] Añadir nombres reales de los chefs cuando estén disponibles
- [ ] Actualizar menú con carta real de OpenTable / restaurante
- [ ] Decidir si se quiere un color diferente para el acento (¿dorado más cálido, plateado, blanco roto?)
- [ ] Revisar si añadir sección de maridaje de vinos o menú degustación en el futuro
