# Barra de Navegación Principal

## Ficha del Componente

**Nombre del componente:** Barra de Navegación Principal  
**Propósito:** Permitir al usuario desplazarse entre las secciones principales del sitio e iniciar sesión.  
**Contexto de uso:** Aparece en la parte superior de todas las páginas del sitio, siempre visible.  
**Usuario primario:** Visitante o usuario autenticado de la plataforma.  
**Acciones que permite realizar:**
- Navegar a secciones principales del sitio
- Expandir submenús desplegables por sección
- Identificar la sección activa mediante línea inferior
- Iniciar sesión a través del botón de sesión
- Interactuar con ítems en estado hover, activo y disabled

---

## Mapa Atomic Design

### ⚛ Átomos
| Átomo | Descripción |
|-------|-------------|
| Color primario | `#800080` |
| Color secundario | `#B266B2` |
| Color fondo | `#1A0A1A` |
| Color botón | `#800080` |
| Color botón Hover | `#4D004D` |
| Color texto | `#F5F0F5` |
| Color texto seleccionado | `#E6B3E6` |
| Tipografía sección | "Bungee Inline" |
| Tipografía subsección | "Unica One" |
| Ícono del sistema | SVG genérico del sistema |
| Ícono desplegable | Flecha (▾) |
| Ícono de usuario | Silueta de persona |
| Estado activo/seleccionado | Línea inferior |
| Estado disabled | Opacidad 40% |
| Texto "Iniciar sesión" | Tipografía sección |

### ⬡ Moléculas
| Molécula | Composición |
|----------|-------------|
| Botón | Color primario + Tipografía sección + Color texto |
| Botón activo | Tipografía sección + Color texto seleccionado + Línea inferior |
| Botón disabled | Botón + Opacidad 40% |
| Ítem con submenú | Botón + Ícono desplegable + Tipografía subsección |
| Submenú desplegable | Ítems de subsección + Color fondo + Color secundario |
| Botón de sesión | Ícono de usuario + Texto "Iniciar sesión" + Color botón |

### ◉ Organismo
**Barra de navegación principal:** Logo + Botones de sección + Ítems con submenú desplegable + Estado activo indicado con línea inferior + Botón de iniciar sesión.

---

## Variantes
1. **Variante Desktop** — navegación horizontal completa con todos los ítems visibles
2. **Variante Compacta** — ítems sin label, solo íconos, para viewports reducidos

## Estados documentados
- `default` — botón sin interacción
- `hover` — color de fondo oscurece a `#4D004D`
- `active` — texto en color seleccionado + línea inferior visible
- `disabled` — opacidad 40%, sin pointer events
- `open` (submenú) — dropdown visible con ítems de subsección
