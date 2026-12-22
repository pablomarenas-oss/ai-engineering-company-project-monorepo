# Contexto técnico — TrackFlow

## Stack actual verificado en el repositorio

- Sitio público estático en la raíz: HTML (`index.html`, `application.html`), JavaScript (`nav.js`, `validation.js`) y CSS generado con Tailwind. [README.md](../README.md) · [package.json](../package.json)
- Hito 2: utilidades TypeScript bajo `src/`, con modelos, muestras, colecciones, búsquedas, transformaciones, validaciones y demo. [docs/hito2-utilidades.md](../docs/hito2-utilidades.md) · [src/](../src/)
- Dependencias declaradas en raíz: Tailwind CSS `^3.4.19`, tsx `^4.23.15`, TypeScript `^7.0.2`. [package.json](../package.json)
- El lockfile resuelve Tailwind CSS 3.4.19, tsx 4.23.15 y TypeScript 7.0.2. [package-lock.json](../package-lock.json)
- No se observa framework de frontend ni API/backend implementado en `services/`. [package.json](../package.json) · [services/](../services/)
- `http-server` se invoca por `npx` en `start`, pero no figura en las dependencias directas de raíz. [package.json](../package.json)

## Stack previsto / organización objetivo

El README raíz describe una arquitectura monorepo con interfaces en `uis/`, backend centralizado FastAPI en `services/`, además de áreas para datos, agentes, skills, MCP, workflows, infraestructura y paquetes compartidos. Es la orientación documentada, no una declaración de que esos componentes estén implementados. [README.es.md](../README.es.md)

### Mapa de ubicación acordado para el proyecto

- `uis/website/`: sitio público.
- `uis/backoffice/`: aplicación interna, con su propio layout.
- `services/`: APIs.

**Estado actual:** `uis/website/` y `uis/backoffice/` aún no existen. El sitio del Hito 1 vive hoy en la raíz (`index.html`, `application.html`, `validation.js`, `nav.js`). **No moverlo ni reorganizarlo sin confirmación explícita del usuario.** [README.md](../README.md) · [index.html](../index.html) · [application.html](../application.html) · [uis/](../uis/)

**Regla estructural:** prohibido crear árboles paralelos de apps o duplicar la misma app fuera de su ubicación acordada. Esta regla y el mapa anterior son instrucciones explícitas del usuario para el proyecto; no describen el estado actual del filesystem.

## Comandos reales de `package.json`

| Comando | Qué hace |
|---|---|
| `npm run build:css` | Compila Tailwind desde `src/input.css` a `dist/styles.css` con `--minify`. [package.json](../package.json) |
| `npm start` | Ejecuta `build:css` y luego `npx http-server . -p 3000 -a 0.0.0.0 -c-1 --gzip`. [package.json](../package.json) |
| `npm run typecheck` | Ejecuta `tsc --noEmit`. [package.json](../package.json) |
| `npm run demo` | Ejecuta `tsx src/demo.ts`. [package.json](../package.json) |

Los scripts están declarados en el manifiesto; los resultados de la última ejecución están en [progress.md](./progress.md). [package.json](../package.json)

## Decisiones tomadas y evidencia

| Decisión observada | Motivo documentado | Evidencia |
|---|---|---|
| El sitio del Hito 1 utiliza español como idioma base; el segundo idioma es opcional y recomendado. | El briefing pide elegir un idioma base y mantener calidad/completitud antes de añadir otro. | [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md), `lang="es"` en [index.html](../index.html) |
| Tailwind se compila localmente en vez de cargarse desde CDN. | El README indica que así se genera y versiona el CSS del sitio. | [README.md](../README.md), [package.json](../package.json), [tailwind.config.js](../tailwind.config.js) |
| Las utilidades del Hito 2 están tipadas y separadas por responsabilidad. | La estructura de tipos, muestras, colecciones, búsqueda, transformaciones y validaciones está descrita por el hito. | [docs/hito2-utilidades.md](../docs/hito2-utilidades.md), [src/](../src/) |
| Las funciones del Hito 2 deben ser puras, devolver colecciones nuevas y no mutar las entradas. | Es una decisión explícita de la documentación del hito; el ordenamiento copia antes de ordenar. | [docs/hito2-utilidades.md](../docs/hito2-utilidades.md), [src/utils/collections.ts](../src/utils/collections.ts) |
| Búsquedas retornan índice o `-1`; promedio vacío retorna `0`; máximos/mínimos vacíos retornan `undefined`. | Convenciones declaradas para los casos límite. | [docs/hito2-utilidades.md](../docs/hito2-utilidades.md), [src/utils/search.ts](../src/utils/search.ts), [src/utils/transformations.ts](../src/utils/transformations.ts) |
| La advertencia de bajo volumen no invalida por sí misma la solicitud. | El Hito 2 la devuelve por separado en `advertencias`; la web pide confirmación antes de continuar. | [docs/hito2-utilidades.md](../docs/hito2-utilidades.md), [src/utils/validations.ts](../src/utils/validations.ts), [validation.js](../validation.js) |
| El envío del formulario web es simulado; no hay backend de leads implementado en este flujo. | El código lo comenta explícitamente. | [validation.js](../validation.js) |
| El sitio público se mantiene donde está hasta recibir confirmación para moverlo. | Instrucción explícita del usuario; actualmente las páginas están en raíz. | [index.html](../index.html), [application.html](../application.html) |
| Los validadores del teléfono comparten la regla `/^\+\d{1,3}(?:[\s-]?\d){6,14}$/`. | Decisión aprobada: exige `+` y código de país de 1–3 dígitos, permite separador opcional espacio o guion entre dígitos y limita a 6–14 dígitos después del código; mantiene los validadores web y TypeScript alineados. | [validation.js](../validation.js), [src/utils/validations.ts](../src/utils/validations.ts), decisión del usuario (2026-12-22) |

## Restricciones técnicas y de negocio

- El sitio del Hito 1 debe ser responsive, accesible, SEO-friendly y usar Tailwind; debe presentar almacenes, última milla y logística inversa, cobertura y contacto. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
- El formulario califica empresas de e-commerce, recopila datos de empresa/operación/servicios y excluye la finalidad de tracking de consumidores y devoluciones individuales. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
- Los campos, obligatoriedad, opciones, validaciones, mensajes, límite de comentarios, consentimiento y marcado Schema.org están especificados en el briefing. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
- El dominio opera en Estados Unidos y España; la organización describe dos almacenes y sistemas distintos sin visión global compartida. [CONTEXT.md](../CONTEXT.md)
- El reto elegido es la selección de transportistas, pero el contexto advierte que hoy faltan datos históricos estructurados de rendimiento y costes; esos datos no deben presentarse como medidos o reales sin confirmación. [CONTEXT.md](../CONTEXT.md) · [company-choice.md](../company-choice.md)
- No mover el sitio del Hito 1 desde la raíz sin confirmación del usuario. No crear árboles de aplicaciones paralelos. (Instrucción explícita del usuario; estado observado: [index.html](../index.html), [uis/](../uis/)).

## `.agents/`, `agents/` y `skills/`

- `.agents/` corresponde a configuración del agente de código, no a una aplicación o funcionalidad de TrackFlow. Existe en la raíz e incluye dos reglas y una skill.
- `agents/` y `skills/` son áreas de producto/ingeniería del monorepo para agentes de IA y capacidades reutilizables, según la guía raíz. [README.es.md](../README.es.md) · [agents/README.es.md](../agents/README.es.md) · [skills/README.es.md](../skills/README.es.md)
- No confundir la configuración del agente de código con los agentes/skills que forman parte del trabajo del producto.

## Pendiente de confirmar

- Identidad correcta del CEO: `CONTEXT.md` menciona a Thomas Harry y Daniel Espinoza; `BRIEFING.md` menciona a Thomas Harry y Thomas Espinoza. No asumir cuál es correcto. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md)
- Si se debe mover el sitio desde la raíz a `uis/website/`; no realizar el cambio sin confirmación.
- Implementación y tecnología concreta de `uis/backoffice/` y de las APIs en `services/`; las ubicaciones están acordadas, pero los componentes no existen todavía.
- Los comandos `npm.cmd install`, `npm.cmd run typecheck`, `npm.cmd run demo` y `npm.cmd run build:css` se ejecutaron correctamente en esta actualización; sus resultados y avisos están registrados en [progress.md](./progress.md).
