# Progreso — TrackFlow

## Hitos con entregables presentes

- **Hito 1 — Sitio web público:** hay una landing estática en `index.html`, una página de solicitud en `application.html`, validación/interacción en `validation.js` y navegación en `nav.js`. El CSS fuente y el CSS generado están organizados bajo `src/input.css` y `dist/`. Se consideran entregables presentes, no prueba de despliegue o verificación automatizada. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md) · [index.html](../index.html) · [application.html](../application.html) · [validation.js](../validation.js) · [nav.js](../nav.js) · [README.md](../README.md)
- **Hito 2 — Utilidades de procesamiento:** hay modelos, datos de muestra, utilidades de colecciones/búsqueda/transformación/validación y una demo TypeScript. [docs/hito2-utilidades.md](../docs/hito2-utilidades.md) · [src/](../src/)

**Verificación de ejecución pendiente:** `package.json` define `typecheck`, `demo`, `build:css` y `start`, pero este estado no afirma que se hayan ejecutado con éxito. [package.json](../package.json)

## Estado actual

- El sitio del Hito 1 sigue en la raíz del repositorio. No se mueve sin confirmación explícita del usuario. [index.html](../index.html) · [application.html](../application.html)
- `uis/website/` y `uis/backoffice/` no existen todavía; su ubicación objetivo queda definida en [techContext.md](./techContext.md).
- `services/` contiene documentación, no una API implementada observada. [services/](../services/)
- El reto seleccionado es el motor de selección de transportista; `company-choice.md` lo describe como idea/propuesta, no como funcionalidad de producción. [company-choice.md](../company-choice.md)

## Problemas conocidos

1. **Nombres de CEO incompatibles:** aparecen Thomas Harry, Thomas Espinoza y Daniel Espinoza en los documentos de contexto/briefing. Mantenerlo como pendiente y no escoger un nombre hasta confirmación. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md) · [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
2. **Validación de teléfono inconsistente:** `validation.js` acepta separador opcional espacio o guion tras el código de país y admite guiones en el resto del número; `src/utils/validations.ts` exige un espacio después del código y no acepta guiones. Hay que acordar una regla única antes de alinear validadores. [validation.js](../validation.js) · [src/utils/validations.ts](../src/utils/validations.ts)
3. **Otras diferencias de validación:** el validador web usa el parser `URL`, TypeScript usa regex; la validación web solo verifica que algunas selecciones no estén vacías, mientras TypeScript comprueba opciones cerradas; el texto de error por comentarios excedidos tampoco es idéntico. [validation.js](../validation.js) · [src/utils/validations.ts](../src/utils/validations.ts) · [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
4. **Captura de leads sin backend:** el envío es simulado y no persiste ni transmite solicitudes según el propio comentario del código. [validation.js](../validation.js)
5. **Diferencia entre arquitectura guía y estructura actual:** el README recomienda `uis/` para interfaces y FastAPI centralizada en `services/`, pero el sitio actual permanece en raíz y no hay `uis/website/`, `uis/backoffice/` ni API observada. [README.es.md](../README.es.md) · [README.md](../README.md) · [uis/](../uis/) · [services/](../services/)
6. **Dependencias/ejecución pendientes:** `http-server` se invoca mediante `npx` sin declararse como dependencia directa de raíz; la ejecución de scripts y la instalación no se confirman aquí. [package.json](../package.json) · [package-lock.json](../package-lock.json)

## Próximos pasos

1. Confirmar el nombre correcto del CEO y cualquier uso de esos datos en contenidos. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md) · [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
2. Acordar la regla de teléfono y reconciliar validaciones web/TypeScript con el briefing, sin cambiar código hasta autorización. [validation.js](../validation.js) · [src/utils/validations.ts](../src/utils/validations.ts) · [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)
3. Confirmar si el sitio debe migrarse a `uis/website/`; no moverlo antes de esa confirmación. [README.es.md](../README.es.md) · [index.html](../index.html) · [application.html](../application.html)
4. Definir y priorizar la implementación del backend que recibirá leads y/o APIs en `services/`; hoy no se observa esa implementación. [validation.js](../validation.js) · [services/README.es.md](../services/README.es.md)
5. Verificar en un entorno con dependencias instaladas los comandos `npm run typecheck`, `npm run demo`, `npm run build:css` y `npm start`. [package.json](../package.json)
6. Desarrollar el reto del motor de selección solo después de precisar datos disponibles, criterios y comportamiento esperado; la propuesta está en `company-choice.md` y el contexto indica que faltan métricas históricas estructuradas. [company-choice.md](../company-choice.md) · [CONTEXT.md](../CONTEXT.md)

## Pendiente de confirmar

- Nombre del CEO.
- Migración o permanencia del sitio público en la raíz.
- Regla única de formato telefónico.
- Tecnología, alcance y prioridad de las futuras apps/APIs.
- Datos reales disponibles para seleccionar y evaluar transportistas.
- Estado de ejecución de los comandos npm.
