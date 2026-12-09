# Sistema de identificación · Ruta EBCT

Instrumento web único para la **etapa de identificación** de resultados de investigación en universidades. Integra y consolida los diagnósticos de la **Pontificia Universidad Javeriana**, **Universidad EAFIT** y **Universidad de los Andes** en un solo formulario interactivo que, al final, genera un **one-pager estratégico** y una **hoja de ruta**.

> Versión documentada: **v3** (archivo `sistema_identificacion_v3.html`).

## Qué hace

- Recoge 53 preguntas en 9 secciones (identificación, equipo, respaldo institucional y PI, madurez tecnológica, problema y mercado, alternativas, transferencia, regulación/entorno/impacto y compromisos).
- En las preguntas de mercado, sustitutos y entorno permite elegir entre **«Tengo datos»** o **«Necesito investigarlo»**; lo segundo deja la pregunta sin responder y la lleva a la hoja de ruta como punto por validar.
- Permite **cargar una hoja de ruta previa (.json)** y actualizar solo lo pendiente.
- Incluye **lupas 🔍** con definiciones breves de 28 conceptos técnicos (TRL, TAM/SAM/SOM, FTO, CAGR, etc.).
- Calcula un **semáforo preliminar** (9 categorías, pesos por modalidad) y verifica las **condiciones de ingreso** al programa.
- Genera el **one-pager** imprimible (PDF desde el navegador) y descarga la **hoja de ruta en .json**.
- Funciona 100 % en el navegador: sin servidor, sin base de datos; los datos se guardan solo en el `localStorage` del usuario.

## Archivos del repositorio

| Ruta | Contenido |
|---|---|
| `app/sistema_identificacion_v3.html` | La herramienta (un solo archivo HTML autocontenido, con logos embebidos). **Pendiente de cargar tal cual (ver abajo).** |
| `docs/01-fuentes-y-analisis.md` | Material analizado y cómo se consolidó el instrumento |
| `docs/02-funcionamiento-y-logica.md` | Arquitectura, modelo de datos, puntaje, elegibilidad y hoja de ruta |
| `docs/03-manual-de-uso.md` | Manual paso a paso para usuarios |
| `docs/04-banco-de-preguntas.md` | Listado completo de las 53 preguntas |

## Cómo cargar el HTML sin modificarlo

El HTML pesa ~290 KB porque incluye los logos institucionales en base64. Para conservarlo idéntico:

1. En GitHub, abre la carpeta `app/` (o la raíz) → **Add file → Upload files**.
2. Arrastra `sistema_identificacion_v3.html` y haz commit.

## Publicar en la web (GitHub Pages)

Con el HTML cargado: **Settings → Pages → Deploy from a branch → `main` / carpeta raíz** (o copia el archivo como `index.html`). También puede desplegarse en Vercel como sitio estático.

## Uso rápido

Abre el HTML en cualquier navegador moderno. No requiere instalación.

## Estado y pendientes

- La modalidad «Creación artística» (presente en la Matriz de evaluación fuente) **no está activa en v3**: solo están Innovación tecnológica e Innovación social.
- Pendiente incorporar las preguntas del diagnóstico CRL de EAFIT y el instrumento de equipo de la etapa siguiente.
- El semáforo es **indicativo**; los comentarios abiertos de la Matriz (rangos de equipo, madurez TRL/SRL/EMA) deben cerrarse antes de usarlo como puntaje oficial.
