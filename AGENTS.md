# Instrucciones para agentes

## Inicio de cada sesión

1. Lee, en este orden:
   1. [memory-bank/projectbrief.md](memory-bank/projectbrief.md)
   2. [memory-bank/techContext.md](memory-bank/techContext.md)
   3. [memory-bank/progress.md](memory-bank/progress.md)
2. Lee las reglas aplicables de [.agents/rules/](.agents/rules/). Aplica siempre `ubicacion-codigo.md` a creación o movimiento de código y `validaciones-formulario.md` cuando trabajes con sus patrones de archivo.
3. Revisa [.agents/skills/](.agents/skills/) y usa la skill que corresponda a la tarea. Por ejemplo, [actualizar-campo-formulario/SKILL.md](.agents/skills/actualizar-campo-formulario/SKILL.md) aplica a cambios de un único campo del formulario.

## Flujo obligatorio antes de cada commit

Sigue estos pasos en orden. No hagas commit hasta completar todos y recibir mi aprobación explícita.

1. Confirma que la rama actual no es `main`. Si lo es, detente y pregunta; no cambies de rama por tu cuenta.
2. Revisa `git diff` y `git diff --cached`; identifica los cambios propios, verifica que estén dentro del alcance y no incluyas cambios ajenos o fuera de alcance. No descartes cambios preexistentes de otras personas.
3. Comprueba y aplica las reglas pertinentes de [.agents/rules/](.agents/rules/).
4. Ejecuta `npm run typecheck`, `npm run demo` y `npm run build:css`. Si alguno falla, informa el error y no hagas commit.
5. Actualiza [memory-bank/progress.md](memory-bank/progress.md) con el estado verificado. Si hubo una decisión técnica, propón el cambio correspondiente a [memory-bank/techContext.md](memory-bank/techContext.md); no lo apliques sin mi confirmación explícita.
6. Muéstrame el resumen de los cambios y el mensaje de commit propuesto. Espera mi aprobación explícita antes de hacer commit.

## Archivos protegidos

No modifiques sin mi confirmación explícita:

- [BRIEFING.md](BRIEFING.md), [CONTEXT.md](CONTEXT.md), [company-choice.md](company-choice.md) y cualquier archivo de [docs/briefings/](docs/briefings/).
- [memory-bank/projectbrief.md](memory-bank/projectbrief.md), [memory-bank/techContext.md](memory-bank/techContext.md) y este [AGENTS.md](AGENTS.md).
- Cualquier archivo o carpeta de [.agents/](.agents/) y [.devcontainer/](.devcontainer/).
- [package.json](package.json), [package-lock.json](package-lock.json) y los archivos del sitio ubicados en la raíz.

## Detente y pregunta

Detente antes de actuar y pregunta si encuentras datos contradictorios, necesitas agregar dependencias, crear una carpeta de primer nivel, borrar archivos o moverlos. No resuelvas estas decisiones por suposición.

## Prohibiciones

- No hagas push directo a `main`.
- No guardes secretos ni credenciales en el repositorio.
- No edites manualmente archivos de `dist/`; regénéralos con los comandos correspondientes.
