# Funcionamiento y lógica

## Arquitectura

- **Un solo archivo HTML** con CSS y JavaScript embebidos (sin frameworks ni backend).
- Fuente: Plus Jakarta Sans (Google Fonts, con fuentes de sistema como respaldo).
- Logos como imágenes base64 incrustadas.
- Estado en memoria (`A`) y persistencia automática en `localStorage` bajo la clave `supra_ident_v1`.

## Estructura de datos

- `SEC`: 9 secciones (A–I).
- `Q`: 53 preguntas. Cada una tiene `id`, sección `s`, texto `q`, ayuda opcional `h`, `req` (obligatoria), `gate` (permite «Necesito investigarlo»), `type:'team'` (tabla de equipo) y `fields` (campos: `text`, `long`, `select`, `multi`).
- `GL`: glosario de las lupas (28 conceptos); puede traer varias definiciones (`l`) o una (`d`) con ejemplo opcional (`e`).
- Respuestas: claves `ID.campo` (p. ej. `E6.v`), modo de la pregunta con `ID.__m` (`data` o `search`) y tabla de equipo en `B1`.

## Estado de cada pregunta

| Estado | Condición |
|---|---|
| `ok` | Campos obligatorios completos (equipo: 2 o más integrantes con nombre) |
| `partial` | Algunos campos obligatorios completos |
| `empty` | Nada respondido |
| `search` | Pregunta con compuerta marcada «Necesito investigarlo» |

Una pregunta es **pendiente** si su estado no es `ok`.

## Preguntas con compuerta (datos vs. investigar)

E6 (tamaño de mercado), E7 (mercados), E8 (tendencias), F1 (productos comerciales), F2 (patentes) y H3 (entorno PETE). Con «Necesito investigarlo» no se piden campos y la pregunta pasa a la hoja de ruta.

## Semáforo preliminar

Nueve categorías con pesos según la modalidad (A6):

| Categoría | Tecnológica | Social |
|---|---|---|
| Validación y relevancia del problema | 16 | 15 |
| Solución vs. alternativas | 16 | 15 |
| Tamaño de mercado | 15 | 15 |
| Madurez (TRL) | 8 | 7 |
| Conformación del equipo | 9 | 9 |
| Riesgo en propiedad intelectual | 10 | 7 |
| Entorno macro (PETE) | 8 | 10 |
| Impacto social, cultural y ambiental | 8 | 15 |
| Barreras legales y regulatorias | 10 | 7 |

**Nivel por categoría (1–4)** derivado de las respuestas:

- Problema (E2): solo experiencia = 1; fuentes secundarias = 2; entrevistas/encuestas = 3; pilotos o compromisos de uso = 4.
- Diferenciación (F3): posición de la opción elegida (1–4).
- Mercado (E6): <50 M = 1; 50–250 M = 2; 250–500 M = 3; >500 M = 4. «Investigar» = por validar.
- TRL (D1): TRL 1–3 = 1; TRL 4 = 2; TRL 5–6 = 3; TRL 7–9 = 4.
- Equipo (B4), PI (C4), PETE (H3), impacto (H4): posición de la opción (1–4).
- Regulación (H1): no identificados = 1; identificados = 2; ruta definida = 2; en ejecución = 3; cumplidos = 4.

**Puntaje** = suma de `peso × factor`, con factores por nivel: N1 = 0, N2 = 0,333, N3 = 0,667, N4 = 1. Las categorías sin evidencia («por validar») puntúan 0 y se reporta la **cobertura** (suma de pesos evaluados).

**Umbrales:** <25 Nivel 1 Riesgo alto · 25–50 Nivel 2 Exploración · 50–75 Nivel 3 Validación · ≥75 Nivel 4 Consolidación.

## Condiciones de ingreso (Jornada 3)

Se evalúan automáticamente como Cumple / No cumple / En trámite / Sin dato:

1. TRL 4 o superior (D1).
2. Equipo de 2 o más personas (B1).
3. Al menos un investigador de la universidad (B1, vínculo).
4. PI 100 % de la universidad o compartida con acuerdo formal (C3).
5. Carta de la institución de origen (C1; «En trámite» = parcial).
6. Compromiso de 16 semanas (C7).

## Hoja de ruta

Se construye con tres fuentes y se ordena por prioridad, eliminando acciones duplicadas:

- **Prioridad alta, «Antes de aplicar»:** condiciones de ingreso que no cumplen, están en trámite o sin dato; preguntas obligatorias sin responder.
- **Prioridad media, «Sprint 1 (sem. 1–4)»:** preguntas marcadas «Necesito investigarlo» y categorías en nivel 1.
- **Prioridad normal, «Sprints 2–3 (sem. 5–12)»:** categorías en nivel 2, con una acción sugerida por categoría.

La columna «Responsable» se deja en blanco para completarla.

## Modo actualización

Al cargar un `.json`, se restauran las respuestas, se activa el modo actualización, solo se muestran las preguntas pendientes (con opción «Mostrar todas») y se salta a la primera sección con pendientes.

## Archivo .json exportado

```json
{
  "tool": "suprasistema-identificacion-ebct",
  "version": 1,
  "date": "ISO-8601",
  "answers": { "A1.v": "...", "E6.__m": "search", "B1": [ {"n":"..."} ] },
  "meta": {},
  "summary": { "project": "", "score": 0, "level": "", "pending": [], "toValidate": [], "roadmap": [] }
}
```

Para retomar el proceso solo se usa `answers`; `summary` es informativo.

## Privacidad

Todo se procesa en el navegador. No hay envío de datos a servidores; el guardado es local (`localStorage`). Para impresión, los controles y las lupas se ocultan (`@media print`).
