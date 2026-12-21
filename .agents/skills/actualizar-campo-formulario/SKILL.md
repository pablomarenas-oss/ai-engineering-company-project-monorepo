---
name: actualizar-campo-formulario
description: Agrega o modifica un único campo del formulario de solicitud de información de TrackFlow manteniendo sincronizados HTML, JavaScript, modelo y validaciones TypeScript; úsala cuando una solicitud concreta afecte a un solo campo del formulario.
---

# Actualizar un campo del formulario de TrackFlow

## Cuándo usarla

- Cuando el usuario solicite agregar o modificar **un solo campo** del formulario de solicitud de información de TrackFlow.
- Cuando el cambio de ese campo deba reflejarse en `application.html`, `validation.js`, `src/types/models.ts` y `src/utils/validations.ts`.
- Actualiza `src/data/sample.ts` cuando el modelo cambie de forma que los datos de ejemplo deban incluir el campo o demostrar la regla nueva.

## Cuándo no usarla

- Cuando se soliciten varios campos, una reestructuración general del formulario, un rediseño visual o una refactorización amplia: delimita el trabajo y pregunta qué alcance se desea antes de aplicar esta skill.
- Para cambiar solo estilos, navegación, contenido fuera del formulario, backend o persistencia de leads.
- Si el cambio requerido afecta a más de un campo o fuerza decisiones de dominio no especificadas: detente y pide aclaración; no amplíes el alcance por tu cuenta.
- No ejecutes cambios de código si el usuario solo pide crear, revisar o explicar la skill.

## Inputs necesarios

Antes de editar, identifica el único campo solicitado y confirma estos datos con el usuario cuando no estén explícitos en `docs/briefings/hito1-sitio-web.md` o en la petición:

| Input | Qué debe quedar definido |
|---|---|
| Nombre del campo | Etiqueta visible y nombre/identificador de dominio coherente entre HTML y TypeScript. |
| Tipo | Tipo de control HTML y representación de datos en TypeScript. |
| Obligatorio | Sí o no; incluye cómo representar ausencia o valor vacío. |
| Regla de validación | Regla observable y precisa, incluidos límites o tratamiento de espacios/casos límite si son necesarios. |
| Mensaje de error exacto | Texto literal que mostrará la web y que devolverá la validación TypeScript. |
| Opciones, si aplica | Valores permitidos y etiquetas visibles; para checkbox/radio, cardinalidad y requisito de selección. |

**No asumas ni inventes un input obligatorio.** Si falta alguno de los datos necesarios para implementar el campo, pregunta y no edites hasta recibir respuesta. Si el campo existente del briefing aporta ese dato, úsalo y señala la fuente.

### Referencia actual de campos del briefing

Esta tabla refleja `docs/briefings/hito1-sitio-web.md`. Para modificar o sustituir uno de estos campos, úsala como fuente inicial y comprueba que el usuario no pidió una regla distinta. Las opciones se indican literalmente según el briefing; las etiquetas/valores concretos de implementación también deben cotejarse con el HTML y el modelo actuales.

| Nombre del campo | Tipo | Obligatorio | Regla de validación | Mensaje de error exacto | Opciones si aplica |
|---|---|---:|---|---|---|
| Nombre de la empresa | `text` | Sí | Mínimo 2 caracteres | `El nombre de la empresa debe tener al menos 2 caracteres` | — |
| Persona de contacto | `text` | Sí | Mínimo 2 palabras (nombre y apellido) | `Ingresa nombre y apellido del contacto` | — |
| Email corporativo | `email` | Sí | Formato válido de email; el briefing especifica `@` y dominio | `Ingresa un email corporativo válido (ejemplo: <nombre@empresa.com>)` | — |
| Teléfono | `tel` | Sí | Formato `+[código país] [número]` | `El teléfono debe incluir código de país (ejemplo: +1 213 555 0147)` | — |
| Sitio web de la empresa | `url` | No | Si se proporciona, URL válida que comienza con `http://` o `https://` | `Si incluyes sitio web, debe ser una URL válida` | — |
| País de operación principal | `select` | Sí | Seleccionar una opción permitida | `Selecciona el país de operación principal` | Estados Unidos / España / Ambos / Otro |
| Tipo de producto | `select` | Sí | Seleccionar una opción permitida | `Selecciona el tipo de producto que manejas` | Moda / Electrónica / Cosmética / Alimentación / Otro |
| Volumen mensual estimado de envíos | `select` | Sí | Seleccionar una opción permitida | `Selecciona el volumen mensual estimado` | 0-100 / 101-500 / 501-2000 / 2000+ / No estoy seguro |
| Servicios de interés | `checkbox` | Sí | Seleccionar al menos uno; selección múltiple | `Selecciona al menos un servicio de interés` | Almacenaje / Última milla / Logística inversa |
| ¿Actualmente trabajas con otro 3PL? | `radio` | Sí | Seleccionar una opción permitida | `Indica si actualmente trabajas con otro proveedor logístico` | Sí / No / Estoy evaluando opciones |
| Comentarios o necesidades específicas | `textarea` | No | Máximo 500 caracteres; el briefing pide contador visible | `Los comentarios no pueden exceder 500 caracteres (quedan X)` — reemplazar `X` según el texto definido para el caso | — |
| Acepto política de privacidad | `checkbox` | Sí | Debe estar marcado para enviar | `Debes aceptar la política de privacidad para continuar` | Marcado / sin marcar |

**Regla ante contradicciones:** la tabla transcribe el briefing, no resuelve discrepancias conocidas. Por ejemplo, la regla telefónica actualmente difiere entre `validation.js` y `src/utils/validations.ts`; el mensaje de email en el código no coincide literalmente con el marcador entre ángulos del briefing, y el texto dinámico de comentarios está expresado de forma distinta. Si el campo elegido tiene una discrepancia entre briefing, HTML, JavaScript, modelo o validador, detente, describe cada versión y pregunta cuál debe prevalecer. No elijas silenciosamente una.

## Pasos

1. Lee `docs/briefings/hito1-sitio-web.md`, esta skill y `.agents/rules/validaciones-formulario.md`. Lee también `memory-bank/techContext.md` y `memory-bank/progress.md` para respetar ubicaciones y discrepancias ya registradas.
2. Revisa el estado del árbol de trabajo antes de editar. No sobrescribas cambios preexistentes de otros trabajos; informa si interfieren.
3. Confirma que la petición afecta a un solo campo. Completa todos los inputs obligatorios de la tabla anterior. Si falta alguno, pregunta y espera respuesta.
4. Inspecciona la definición actual del campo en los cuatro archivos objetivo: `application.html`, `validation.js`, `src/types/models.ts` y `src/utils/validations.ts`. Compara además su especificación con el briefing. Si hay cualquier contradicción material, detente y pregunta antes de cambiar código.
5. Define una sola especificación aprobada del campo: etiqueta/nombre, tipo, obligatoriedad, regla, mensaje literal y opciones. Úsala como referencia para todos los cambios; no alteres otros campos ni reglas ajenas.
6. Actualiza la interfaz en `application.html` (control, nombre/identificador, estado obligatorio/opcional, opciones y asociación accesible del error) y su comportamiento en `validation.js` (lectura del valor, validación, mensaje y eventos necesarios).
7. Actualiza `src/types/models.ts` para representar el campo y, cuando corresponda, sus opciones mediante tipos coherentes. Actualiza `src/utils/validations.ts` para aplicar la misma regla runtime y devolver el mismo mensaje literal que la web.
8. Si el tipo o la obligatoriedad de `SolicitudInformacion` cambia, o si hacen falta casos de ejemplo para demostrar la nueva regla, actualiza `src/data/sample.ts`: ajusta las solicitudes de muestra para que cumplan el modelo y añade/ajusta un caso que ejercite la regla, sin convertir los datos ficticios en datos reales. Si no es necesario por el cambio, no lo edites.
9. Ejecuta los comandos de aceptación de abajo. Para comprobar equivalencia, usa el mismo valor y contexto en el formulario web y en la función TypeScript correspondiente; compara validez y texto literal. Si la validación web no puede probarse con los medios disponibles, indícalo como pendiente, no afirmes que pasó.
10. Revisa `git diff --name-only` y el diff completo. Solo deben aparecer los cuatro archivos objetivo y, cuando esté justificado, `src/data/sample.ts`; `dist/styles.css` solo es admisible si cambia de forma efectiva como resultado de clases Tailwind necesarias para el campo. Si aparece cualquier otra ruta, no la incluyas por defecto: explica el motivo y solicita aprobación, o revierte únicamente los cambios que haya introducido esta tarea.

## Output esperado

- Un solo campo agregado o modificado de forma consistente en la interfaz web, el validador JavaScript, el modelo TypeScript y el validador TypeScript.
- Cambios de `src/data/sample.ts` únicamente cuando se necesiten para respetar el modelo o demostrar el campo/regla.
- Resumen del campo y de los archivos tocados, resultado de cada prueba y salida/estado de `git diff --name-only`.
- Cualquier duda o contradicción no resuelta debe quedar como pendiente; no declarar aceptación completa mientras exista.

## Criterios de aceptación

- [ ] **Alcance:** exactamente un campo fue agregado o modificado. **Prueba:** revisar el diff completo y confirmar que los demás campos y reglas no cambiaron.
- [ ] **Especificación:** nombre, tipo, obligatoriedad, regla, opciones y mensaje coinciden con la especificación aprobada y el briefing. **Prueba:** cotejo manual de `docs/briefings/hito1-sitio-web.md` y los cuatro archivos.
- [ ] **Typecheck:** termina sin errores. **Comando:** `npm run typecheck`.
- [ ] **Demo:** termina sin errores y muestra resultados esperados para los datos de ejemplo. **Comando:** `npm run demo`; comprobar especialmente el caso de muestra nuevo o ajustado y sus salidas de validación.
- [ ] **CSS:** la compilación termina sin errores. **Comando:** `npm run build:css`.
- [ ] **Paridad válido/inválido:** el mismo valor válido y el mismo valor inválido, en el mismo contexto de formulario, producen el mismo resultado (válido/inválido) en la web y en TypeScript. **Prueba manual:** abrir la página servida con `npm start`, probar los valores en el formulario y observar envío/error; probar los mismos datos con la función de validación TypeScript correspondiente mediante el demo o una ejecución local equivalente. Registrar los valores y resultados comparados.
- [ ] **Paridad de mensaje:** ante el valor inválido anterior, la web y TypeScript muestran/devuelven exactamente el mismo mensaje, incluidos acentos, puntuación, espacios y cualquier parte dinámica. **Prueba manual:** comparar el texto del error en pantalla con el texto devuelto por TypeScript.
- [ ] **Archivos previstos:** el diff solo contiene rutas autorizadas para esta tarea. **Comando:** `git diff --name-only`; la lista prevista es `application.html`, `validation.js`, `src/types/models.ts`, `src/utils/validations.ts`, más `src/data/sample.ts` si corresponde y `dist/styles.css` solo si la compilación produjo un cambio requerido. No incluir archivos ajenos.
- [ ] **Sin contradicciones pendientes:** ninguna discrepancia aplicable al campo se resolvió por suposición. **Prueba:** revisión manual de los cinco artefactos del contrato: briefing y cuatro archivos; si queda una, detenerse y preguntar, dejando sin marcar los criterios de paridad afectados.
