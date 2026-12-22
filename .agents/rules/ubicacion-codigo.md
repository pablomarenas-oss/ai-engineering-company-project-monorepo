# Ubicación del código

- **Nombre:** Ubicación del código
- **Alcance:** Siempre activa; aplica a toda creación o movimiento de código y archivos de aplicación en este monorepo.
- **Justificación:** Mantener cada responsabilidad en su ubicación acordada evita duplicación y árboles de aplicaciones paralelos.
- **Archivo(s) del repo que la motivan:** `memory-bank/techContext.md` (mapa de ubicación, estado y prohibición de árboles paralelos); `README.es.md` (guía de carpetas); `uis/README.es.md` (responsabilidad de interfaces).

## Instrucciones accionables

1. Antes de crear, mover o reorganizar cualquier componente, lee el README de la carpeta destino y aplica sus convenciones. Si no existe un README allí, revisa el README de su carpeta padre más cercana; no inventes convenciones incompatibles.
2. Coloca el código según esta responsabilidad:
   - `uis/website/`: interfaz y assets del sitio público.
   - `uis/backoffice/`: aplicación interna y su layout propio; no mezcles su layout con el del sitio público.
   - `services/`: APIs y lógica de backend relacionada; no crees otra API fuera de esta ubicación acordada.
   - `packages/`: librerías, tipos o código reutilizable por más de una aplicación o servicio.
   - `data/`: datos crudos, pipelines, datos procesados y conjuntos de evaluación, en la subcarpeta correspondiente.
3. No crees árboles paralelos de aplicaciones, copias de una app en otra carpeta, ni directorios alternativos como `apps/`, `frontend/` u otro nivel de apps sin confirmación explícita.
4. El sitio del Hito 1 existe actualmente en la raíz (`index.html`, `application.html`, `validation.js`, `nav.js`). No lo muevas a `uis/website/` ni lo reorganices sin confirmación explícita del usuario.
5. Si una tarea exige ubicar una app nueva donde el mapa no define claramente el destino, detente y pregunta antes de crear archivos.

## Ejemplo correcto

Antes de añadir una pantalla interna, leer `uis/README.es.md` y el README de la carpeta destino si existe; implementar la app bajo `uis/backoffice/` con su propio layout y sin duplicar allí el sitio público.

## Ejemplo incorrecto

Crear `apps/backoffice/` o `frontend/website/` como árbol alternativo, o mover el sitio raíz a `uis/website/` sin confirmación.
