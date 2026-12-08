# Altura Cowork

Landing page para **Altura Cowork**, un espacio de coworking con sedes en El Poblado, Laureles y Envigado (Medellín). Presenta los espacios, las preguntas frecuentes, las opiniones de la comunidad y los planes de precios.

## Tecnologías

- HTML5 semántico
- [Tailwind CSS v4](https://tailwindcss.com/) (instalación local con CLI)
- CSS propio para el degradado del hero, el acordeón y el carrusel
- JavaScript vanilla (menú móvil, validación de correo y carrusel)
- Tipografía [Poppins](https://fonts.google.com/specimen/Poppins) (Google Fonts)

## Estructura del proyecto

```
altura-landing/
├── index.html      # Estructura de la página
├── styles.css      # Código fuente: tokens de diseño y estilos propios
├── dist.css        # CSS compilado (generado, es el que lee el navegador)
└── README.md
```

## Secciones

1. **Inicio:** título, descripción y formulario para reservar una visita.
2. **Nosotros:** presentación de las sedes.
3. **Espacios:** escritorio flexible, oficina privada y salas de reunión.
4. **Preguntas:** acordeón de preguntas frecuentes y suscripción al boletín.
5. **Opiniones:** testimonios de la comunidad (carrusel con indicadores en móvil).
6. **Precios:** planes Flexible, Equipo y Empresa.

## Sistema de diseño

Los tokens están definidos en `styles.css` dentro de `@theme` y se usan como clases de Tailwind (`bg-surface`, `text-accent`, `rounded-pill`, etc.).

| Token | Valor | Uso |
|---|---|---|
| `--color-bg` | `#0F1720` | Fondo general |
| `--color-surface` | `#1A2535` | Tarjetas |
| `--color-footer` | `#131D2A` | Pie de página |
| `--color-accent` | `#FFB347` | Botones, íconos y detalles |
| `--color-text` | `#FFFFFF` | Títulos y texto principal |
| `--color-muted` | `#94A3B8` | Párrafos secundarios |
| `--color-on-accent` | `#0F1720` | Texto sobre fondo ámbar |
| `--color-error` | `#FF6B6B` | Correo inválido |

- **Tipografía:** Poppins, pesos 400, 500, 600 y 700.
- **Radio píldora:** `999px` (botones, inputs y etiquetas).
- **Radio tarjeta:** `20px`.

## Cómo ejecutarlo

Necesitas [Node.js](https://nodejs.org/) instalado.

1. Clona el repositorio y entra a la carpeta del proyecto:

   ```bash
   git clone <url-del-repositorio>
   cd <carpeta-del-proyecto>
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Compila el CSS (déjalo corriendo mientras editas):

   ```bash
   npx @tailwindcss/cli -i ./styles.css -o ./dist.css --watch
   ```

4. Abre `index.html` en el navegador (por ejemplo, con la extensión Live Server de VS Code).

> Si solo quieres ver la página, no necesitas instalar nada: `dist.css` ya viene compilado, basta con abrir `index.html`.

## Características

- Diseño responsive (móvil y escritorio).
- Menú desplegable en móvil.
- Acordeón de preguntas frecuentes con `<details>`.
- Carrusel de opiniones con indicadores en móvil.
- Validación de correo con mensaje de error en los dos formularios.
- Foco visible para navegación con teclado y respeto a `prefers-reduced-motion`.

## Notas

- La foto de la sección "Nosotros" debe guardarse en `img/nosotros.jpg`. Si no existe, se muestra una tarjeta de color.
- Si cambias clases de Tailwind en el HTML, vuelve a compilar para actualizar `dist.css`.

##Ver en Vivo

Visita el sitio ahora mismo: [Ver en vivo](file:///C:/Users/Aska/OneDrive/Desktop/DesarrolloRiwi/AlturaCowork/altura-landing-Laura-Trujillo/index.html)

## Autora

Laura Daniela Trujillo Martínez