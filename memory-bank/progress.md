# Progreso — TrackFlow

## Hitos con entregables presentes

- **Hito 1 — Sitio web público:** hay una landing estática en `index.html`, una página de solicitud en `application.html`, validación/interacción en `validation.js` y navegación en `nav.js`. El CSS fuente y el CSS generado están organizados bajo `src/input.css` y `dist/`. Se consideran entregables presentes, no prueba de despliegue o verificación automatizada. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md) · [index.html](../index.html) · [application.html](../application.html) · [validation.js](../validation.js) · [nav.js](../nav.js) · [README.md](../README.md)
- **Hito 2 — Utilidades de procesamiento:** hay modelos, datos de muestra, utilidades de colecciones/búsqueda/transformación/validación y una demo TypeScript. [docs/hito2-utilidades.md](../docs/hito2-utilidades.md) · [src/](../src/)

**Verificación de ejecución:** los comandos `npm.cmd install`, `npm.cmd run typecheck`, `npm.cmd run demo` y `npm.cmd run build:css` se ejecutaron para esta actualización; sus resultados se registran al final.

## Estado actual

- El sitio del Hito 1 sigue en la raíz del repositorio. No se mueve sin confirmación explícita del usuario. [index.html](../index.html) · [application.html](../application.html)
- `uis/website/` y `uis/backoffice/` no existen todavía; su ubicación objetivo queda definida en [techContext.md](./techContext.md).
- `services/` contiene documentación, no una API implementada observada. [services/](../services/)
- El reto seleccionado es el motor de selección de transportista; `company-choice.md` lo describe como idea/propuesta, no como funcionalidad de producción. [company-choice.md](../company-choice.md)

## Problemas conocidos

1. **Nombres de CEO incompatibles:** `CONTEXT.md` menciona Thomas Harry y Daniel Espinoza; `BRIEFING.md` menciona Thomas Harry y Thomas Espinoza. Mantenerlo como pendiente y no escoger un nombre hasta confirmación. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md)
2. **Teléfono resuelto:** ambos validadores aplican `/^\+\d{1,3}(?:[\s-]?\d){6,14}$/` y conservan el mensaje de error actual. [validation.js](../validation.js) · [src/utils/validations.ts](../src/utils/validations.ts)
3. **Otras diferencias de validación:** el validador web usa el parser `URL`, TypeScript usa regex; la validación web solo verifica que algunas selecciones no estén vacías, mientras TypeScript comprueba opciones cerradas; el texto de error por comentarios excedidos tampoco es idéntico. [validation.js](../validation.js) · [src/utils/validations.ts](../src/utils/validations.ts) · [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
4. **Captura de leads sin backend:** el envío es simulado y no persiste ni transmite solicitudes según el propio comentario del código. [validation.js](../validation.js)
5. **Diferencia entre arquitectura guía y estructura actual:** el README recomienda `uis/` para interfaces y FastAPI centralizada en `services/`, pero el sitio actual permanece en raíz y no hay `uis/website/`, `uis/backoffice/` ni API observada. [README.es.md](../README.es.md) · [README.md](../README.md) · [uis/](../uis/) · [services/](../services/)
6. **Dependencias:** `http-server` se invoca mediante `npx` sin declararse como dependencia directa de raíz. [package.json](../package.json) · [package-lock.json](../package-lock.json)

## Próximos pasos

1. Confirmar el nombre correcto del CEO y cualquier uso de esos datos en contenidos. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md)
2. Confirmar si el sitio debe migrarse a `uis/website/`; no moverlo antes de esa confirmación. [README.es.md](../README.es.md) · [index.html](../index.html) · [application.html](../application.html)
3. Definir y priorizar la implementación del backend que recibirá leads y/o APIs en `services/`; hoy no se observa esa implementación. [validation.js](../validation.js) · [services/README.es.md](../services/README.es.md)
4. Desarrollar el reto del motor de selección solo después de precisar datos disponibles, criterios y comportamiento esperado; la propuesta está en `company-choice.md` y el contexto indica que faltan métricas históricas estructuradas. [company-choice.md](../company-choice.md) · [CONTEXT.md](../CONTEXT.md)

## Resultados de comandos npm (2026-12-22)

- `npm.cmd install`: correcto; 77 paquetes añadidos, 78 auditados y 0 vulnerabilidades. Aviso de `esbuild@0.28.2`: su script `postinstall` no está aprobado por `allowScripts`.
- `npm.cmd run typecheck`: correcto (`tsc --noEmit`, sin errores).
- `npm.cmd run demo`: correcto; las solicitudes válidas de muestra y los carriers de muestra validan; el caso de solicitud inválida intencional muestra sus errores esperados.
- `npm.cmd run build:css`: correcto; Tailwind compiló `dist/styles.css` en 341 ms. Aviso: `caniuse-lite` está desactualizado.

## Pendiente de confirmar

- Nombre del CEO.
- Migración o permanencia del sitio público en la raíz.
- Tecnología, alcance y prioridad de las futuras apps/APIs.
- Datos reales disponibles para seleccionar y evaluar transportistas.
