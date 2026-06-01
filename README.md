# Centro de Negocios Santiago — Landing Page

**Alumno:** Kurt Neumann  
**Sección:** 51  
**Evaluación:** 3  
**Framework:** Astro 5 + Bootstrap 5.3  
**CMS:** Content Collections (Markdown + Frontmatter)

---

## Descripción del Proyecto

Landing page institucional para el **Centro de Negocios Santiago de SERCOTEC**, organismo que ofrece servicios integrales de apoyo y acompañamiento a micro, pequeñas y medianas empresas en la comuna de Santiago.

El sitio está construido con **Astro** (framework web estático) y **Bootstrap 5.3** (sistema de diseño responsive), siguiendo un enfoque **Jamstack**: el contenido se gestiona mediante archivos Markdown con frontmatter (YAML), se consume en tiempo de build a través de Content Collections, y se genera HTML estático optimizado.

### Objetivos cumplidos

| # | Requisito | Implementación |
|---|-----------|----------------|
| 1 | Tarjeta de servicio reutilizable | `ServiceCard.astro` — imagen, título, descripción, botón "Contáctanos" que pre-rellena el formulario |
| 2 | Carrusel de testimonios responsive | `TestimonialCarousel.astro` — Bootstrap Carousel + dots + controles |
| 3 | CMS integrado | Content Collections con Zod schema — editar markdowns, rebuild, deploy |
| 4 | Guía de buenas prácticas | Este README + estructura del proyecto |
| 5 | Git + GitHub | Branches por funcionalidad, PRs, commits semánticos |
| 6 | Navegación + formulario contacto | `Header.astro` (navbar Bootstrap) + `ContactForm.astro` con validación |
| 9 | Secciones dinámicas desde API | Services, FAQ y Testimonios consumen datos desde Content Collections |
| 10 | Seguridad formularios | Validación cliente (HTML5 + JS), honeypot preparado para servidor |

---

## ¿Por qué Jamstack + Astro?

### Jamstack

Jamstack (JavaScript, APIs, Markup) es un modelo arquitectónico que separa el contenido de la presentación. En lugar de un CMS monólito que renderiza en cada request, Jamstack genera HTML estático en build time y sirve desde CDN.

**¿Por qué tiene sentido acá?**

- **Simplicidad:** el equipo de contenido edita markdowns con frontmatter — no necesita interfaz admin, no necesita backend, no necesita BD
- **Velocidad:** HTML pre-renderizado servido estático → carga instantánea
- **Seguridad:** sin servidor runtime, sin DB, superficie de ataque mínima
- **Escalabilidad:** GitHub + Vercel/Netlify = deploy con cada push
- **Git como CMS:** cada cambio es un commit, versionado, reversible

### Astro

Astro es un framework web que implementa Jamstack de forma nativa:

- **Zero JS por defecto:** el HTML sale limpio, solo carga JS cuando un componente lo pide explícitamente (`client:load`, `client:visible`)
- **Content Collections:** sistema de CMS integrado con Zod para validar frontmatter en build time — ideal para el flujo markdown → página
- **Islas:** componentes interactivos (formulario, carrusel) conviven en una página mayormente estática sin arrastrar JS global
- **Framework-agnóstico:** usa Bootstrap, React, Vue, Svelte — o ninguno. Elegimos Bootstrap por su madurez y accesibilidad out-of-the-box

**Alternativas descartadas:**

| Alternativa | Motivo de rechazo |
|-------------|-------------------|
| Next.js | Overkill para landing page estática, requiere Node runtime en producción |
| WordPress | CMS monolítico, BD, mantenimiento pesado para lo que necesitamos |
| Hugo/11ty | Poderosos pero menos ecosistema de componentes UI |
| Vanilla HTML+JS | Sin sistema de componentes, sin content collections, difícil escalar |

### Conclusión

Jamstack + Astro es el punto óptimo entre potencia y simplicidad para este proyecto: contenido gestionado en markdown, build estático, zero runtime, deploy en segundos.

---

## Stack Tecnológico

| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| Astro | ^5.13 | Framework web estático |
| Bootstrap | 5.3.8 | Sistema de diseño responsive |
| TypeScript | ^5.9 | Tipado seguro |
| Zod | incluido en Astro | Schema validation para content collections |
| Google Fonts | — | Fraunces (display) + Source Sans 3 (body) |

---

## Estructura del Proyecto

```
/
├── public/
│   └── images/            # Assets estáticos (logo, banner, iconos)
├── src/
│   ├── components/
│   │   ├── Header.astro             # Navbar responsive
│   │   ├── Footer.astro             # Pie de página
│   │   ├── ServiceCard.astro        # Tarjeta de servicio reutilizable
│   │   ├── TestimonialCarousel.astro # Carrusel de testimonios
│   │   ├── ContactForm.astro        # Formulario de contacto con validación
│   │   └── FAQAccordion.astro       # Acordeón de preguntas frecuentes
│   ├── content/                     # CMS — archivos markdown con frontmatter
│   │   ├── services/                # Servicios (6 archivos .md)
│   │   ├── testimonials/            # Testimonios (3 archivos .md)
│   │   └── faq/                     # Preguntas frecuentes (5 archivos .md)
│   ├── layouts/
│   │   └── BaseLayout.astro         # Layout base (HTML shell, Bootstrap CSS/JS, fonts)
│   ├── pages/
│   │   └── index.astro              # Landing page principal
│   └── content.config.ts            # Configuración de Content Collections con Zod
├── assets/                          # Fuente de imágenes originales
├── astro.config.mjs                 # Configuración de Astro
├── tsconfig.json                    # Configuración de TypeScript
└── package.json
```

---

## Cómo Correr el Proyecto

### Requisitos

- Node.js >= 18
- npm >= 9

### Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/kurtcito/frontend-unidad-3.git
cd frontend-unidad-3

# 2. Instalar dependencias
npm install

# 3. Iniciar servidor de desarrollo
npm run dev
```

Esto levanta el servidor en `http://localhost:4321`.

### Comandos disponibles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Servidor de desarrollo con recarga en caliente |
| `npm run build` | Genera sitio estático en `dist/` |
| `npm run preview` | Previsualiza el build localmente |

---

## Cómo Trabajar con el Proyecto

### 1. CMS — Gestión de Contenido

El contenido se administra editando archivos Markdown en `src/content/`. Cada archivo tiene una sección de **frontmatter** (YAML entre `---`) y un **body** (contenido principal).

#### Servicios (`src/content/services/`)

```markdown
---
id: diagnostico
titulo: Diagnóstico Empresarial
icono: /images/icon-servicios.png
descripcion: Evaluación integral de tu negocio para identificar fortalezas,
  debilidades y oportunidades de mejora concretas.
---
```

**Campos:**
- `id` — identificador único (para enlazar con el formulario)
- `titulo` — nombre visible del servicio
- `icono` — ruta al ícono en `/images/`
- `descripcion` — texto descriptivo

#### Testimonios (`src/content/testimonials/`)

```markdown
---
nombre: María González
rol: Dueña de Panadería Don Pancho · Santiago Centro
---

El acompañamiento del Centro de Negocios transformó mi negocio...
```

**Campos:**
- `nombre` — nombre del cliente
- `rol` — descripción del negocio/comuna
- **Body** — texto del testimonio

#### FAQ (`src/content/faq/`)

```markdown
---
pregunta: ¿Quiénes pueden acceder a los servicios del Centro de Negocios?
---

Micro, pequeñas y medianas empresas de la comuna de Santiago...
```

**Campos:**
- `pregunta` — texto de la pregunta
- **Body** — texto de la respuesta

> Para agregar un nuevo ítem, crear un nuevo archivo `.md` en la carpeta correspondiente. El schema Zod lo valida automáticamente.

### 2. Componentes

#### ServiceCard

Componente reutilizable para mostrar un servicio. Recibe props y renderiza una tarjeta con ícono, título, descripción y enlace al formulario.

```astro
---
import ServiceCard from '../components/ServiceCard.astro';
---

<ServiceCard
  titulo="Diagnóstico Empresarial"
  icono="/images/icon-servicios.png"
  descripcion="Evaluación integral de tu negocio..."
  servicioId="diagnostico"
/>
```

| Prop | Tipo | Descripción |
|------|------|-------------|
| `titulo` | `string` | Título de la tarjeta |
| `icono` | `string` | Ruta al ícono |
| `descripcion` | `string` | Texto descriptivo |
| `servicioId` | `string` | ID para pre-rellenar el formulario |

#### TestimonialCarousel

Carrusel de testimonios con navegación por dots + controles "Anterior / Siguiente". Usa Bootstrap Carousel nativo.

```astro
---
import TestimonialCarousel from '../components/TestimonialCarousel.astro';
import { getCollection } from 'astro:content';

const testimonios = await getCollection('testimonials');
---

<TestimonialCarousel testimonios={testimonios} />
```

| Prop | Tipo | Descripción |
|------|------|-------------|
| `testimonios` | `Testimonio[]` | Array de testimonios desde Content Collections |

#### FAQAccordion

Acordeón de preguntas frecuentes. Primer ítem abierto por defecto.

```astro
---
import FAQAccordion from '../components/FAQAccordion.astro';
import { getCollection } from 'astro:content';

const faq = await getCollection('faq');
---

<FAQAccordion items={faq} />
```

| Prop | Tipo | Descripción |
|------|------|-------------|
| `items` | `FAQItem[]` | Array de items FAQ desde Content Collections |

#### ContactForm

Formulario de contacto con validación HTML5 + JS. Incluye select de servicio y pre-fill desde tarjetas.

```astro
---
import ContactForm from '../components/ContactForm.astro';
---

<ContactForm />
```

#### Header

Navbar sticky con enlaces a secciones y botón CTA.

```astro
---
import Header from '../components/Header.astro';
---

<Header />
```

### 3. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|------------|---------|
| Archivos `.astro` | PascalCase | `ServiceCard.astro` |
| Archivos `.md` | kebab-case | `plan-mejora.md` |
| Componentes | PascalCase | `TestimonialCarousel.astro` |
| Props | camelCase | `servicioId` |
| CSS classes | Bootstrap + kebab | `card-title`, `text-azul` |
| Assets | kebab-case | `icon-servicios.png` |
| IDs de contenido | kebab-case | `herramientas-digitales` |

### 4. Uso de Variables CSS

El archivo `BaseLayout.astro` define variables globales:

```css
:root {
  --azul: #0c6cb5;
  --azul-oscuro: #094e84;
  --cyan: #3ea4c9;
  --cyan-claro: #e8f4f8;
  --texto: #2d3436;
  --texto-light: #636e72;
}
```

Usar estas variables en lugar de valores hardcodeados para mantener consistencia visual.

### 5. Accesibilidad

- Navegación por teclado (Bootstrap lo maneja nativamente)
- Etiquetas `aria-label` en botones del carrusel
- Atributos `aria-expanded`, `aria-controls` en acordeón FAQ
- Textos alternativos en imágenes relevantes
- Roles semánticos: `header`, `nav`, `section`, `footer`
- `loading="lazy"` en imágenes fuera del viewport

### 6. Git Workflow

```bash
# Crear branch por funcionalidad
git checkout -b feature/service-card

# Commits semánticos
git commit -m "feat: add ServiceCard component with icon and cta link"
git commit -m "fix: carousel arrow alignment on mobile"
git commit -m "docs: update readme with component usage"

# Subir y crear PR
git push origin feature/service-card
# Abrir Pull Request → code review → merge a main
```

**Branches recomendadas:**

| Branch | Propósito |
|--------|-----------|
| `main` | Producción |
| `develop` | Integración |
| `feature/header` | Barra de navegación |
| `feature/service-card` | Tarjetas de servicio |
| `feature/carousel` | Carrusel de testimonios |
| `feature/contact-form` | Formulario con validación |
| `feature/faq-section` | Acordeón FAQ |
| `feature/content-seed` | Poblar contenido markdown |

---

## Uso de IA en el Desarrollo

Este proyecto fue asistido por las siguientes herramientas de inteligencia artificial:

| Herramienta | Rol |
|-------------|-----|
| **deepseek-v4-flash** | Generación de estructura inicial del proyecto, scaffolding de componentes, resolución de bugs |
| **Qwen3.6 Plus** | Refactorización de código, optimización de queries a Content Collections, consejos de accesibilidad |
| **Opencode** | Asistente principal de codificación dentro del agente pi; edición de archivos, debugging y formateo |

La IA se utilizó como **asistente de codificación**, no como reemplazo del criterio de desarrollo. Cada componente fue revisado, modificado y aprobado manualmente para asegurar su correcto funcionamiento y alineación con los requerimientos del brief.

---

## Despliegue

El sitio se despliega como **HTML estático** (generado por `astro build`). Compatible con:

- **Vercel**
- **Netlify**
- **Cloudflare Pages**
- **GitHub Pages**
- Cualquier servidor web estático

```bash
npm run build
# El contenido estático se genera en dist/
```

---

## Licencia

Proyecto académico — Todos los derechos reservados.
