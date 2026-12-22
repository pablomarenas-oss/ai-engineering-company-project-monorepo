# Consistencia de validaciones del formulario

- **Nombre:** Consistencia de validaciones del formulario
- **Alcance:** Por patrón de archivo: `application.html`, `validation.js`, `src/types/models.ts` y `src/utils/validations.ts`. La regla se activa al leer o modificar cualquiera de esos archivos para el formulario del Hito 1.
- **Justificación:** Una definición única de campos, reglas y mensajes evita comportamientos distintos entre la interfaz y las utilidades TypeScript.
- **Archivo(s) del repo que la motivan:** `docs/briefings/hito1-sitio-web.md` (fuente de campos, reglas y mensajes); `memory-bank/progress.md` (discrepancias verificadas entre validadores); `validation.js`; `src/utils/validations.ts`.

## Instrucciones accionables

1. Antes de tocar cualquiera de los cuatro archivos, lee el formulario y las reglas completas en `docs/briefings/hito1-sitio-web.md` y revisa las reglas vigentes en los otros tres archivos.
2. Mantén consistentes entre los cuatro archivos los campos, nombres/conceptos, opcionalidad, opciones admitidas, reglas de validación y mensajes de error definidos por el briefing. Los tipos del modelo deben representar los mismos campos/opciones; las validaciones runtime deben aplicar las mismas reglas.
3. No introduzcas restricciones o relajaciones por conveniencia que no estén respaldadas por el briefing. Si un detalle de implementación exige elegir una regla que el briefing no fija, no presentes una preferencia local como requisito confirmado.
4. Si encuentras una contradicción entre el briefing y cualquiera de los cuatro archivos, o entre esos archivos, detente antes de modificar código y pregunta al usuario qué fuente/regla debe prevalecer. Describe los casos en conflicto y espera respuesta.
5. Tras cualquier cambio autorizado, compara los cuatro archivos con el briefing para comprobar que campos, reglas y mensajes continúan alineados.

## Ejemplo correcto

El briefing define que los comentarios son opcionales y tienen un máximo de 500 caracteres; `application.html`, `validation.js`, el modelo TypeScript y la validación TypeScript reflejan esa misma opcionalidad y límite. Si el formato telefónico aparece discrepante, se informa y se pregunta antes de editar.

## Ejemplo incorrecto

Cambiar solo la expresión regular de `src/utils/validations.ts` para aceptar guiones mientras `validation.js` los acepta de otra forma, sin consultar el briefing y sin detenerse a resolver la discrepancia.
