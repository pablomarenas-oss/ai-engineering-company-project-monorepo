# Resumen del proyecto — TrackFlow

## Empresa y mercados

TrackFlow es una empresa de logística para marcas de e-commerce: almacena inventario, prepara y empaqueta pedidos, coordina entregas de última milla y gestiona devoluciones. Opera en Estados Unidos y España, con almacenes en Los Ángeles y Zaragoza. El contexto la describe con aproximadamente 130 empleados y unos 9 millones de euros de facturación anual. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md)

## Servicios

- **Gestión de almacenes:** almacenamiento, preparación de pedidos e inventario. [BRIEFING.md](../BRIEFING.md)
- **Entregas de última milla:** coordinación con transportistas, seguimiento e incidencias. [CONTEXT.md](../CONTEXT.md)
- **Logística inversa:** gestión de devoluciones y decisiones de reacondicionamiento o descarte. [CONTEXT.md](../CONTEXT.md)

El briefing completo de la empresa y del hito está en [BRIEFING.md](../BRIEFING.md); se enlaza aquí en vez de duplicarlo.

## Áreas, responsables y problemas descritos

| Área | Responsable indicado | Problema descrito |
|---|---|---|
| Operaciones de Almacén | Ana Whitfield | Los dos almacenes usan sistemas distintos, no comparten visibilidad de inventario y parte de la recepción y preparación de pedidos es manual. [CONTEXT.md](../CONTEXT.md) |
| Última Milla y Gestión de Transportistas | Carlos Vega | La asignación y el seguimiento se hacen manualmente por transportista y faltan datos estructurados de rendimiento. [CONTEXT.md](../CONTEXT.md) |
| Logística Inversa | Sofía Ramos | Las devoluciones pasan por revisión humana y no hay criterios consistentes ni visibilidad suficiente de patrones. [CONTEXT.md](../CONTEXT.md) |
| Experiencia del Cliente | Valentina Cruz | Los agentes atienden consultas repetitivas por varios canales sin tickets unificados ni base de conocimiento. [CONTEXT.md](../CONTEXT.md) |
| Comercial y Relación con Clientes | Miguel Torres | Seguimiento de cuentas e informes a clientes manuales; falta visibilidad del riesgo de renovación. [CONTEXT.md](../CONTEXT.md) |
| Personas | Rafael Sanz | Incorporación, accesos y respuestas a consultas internas se gestionan manualmente entre dos marcos laborales. [CONTEXT.md](../CONTEXT.md) |
| Tecnología | Andrés Kim (CTO) | Arquitectura heredada y no documentada, sistemas separados y ausencia de telemetría centralizada. [CONTEXT.md](../CONTEXT.md) |
| Dirección Ejecutiva | CEO con nombre **pendiente de confirmar** | Informes semanales montados manualmente, con datos atrasados y sin una visión unificada por país. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md) |

**Pendiente de confirmar:** la identidad del CEO es contradictoria. [CONTEXT.md](../CONTEXT.md) y [BRIEFING.md](../BRIEFING.md) mencionan Thomas Harry y Thomas Espinoza en distintos pasajes; [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md) menciona a Daniel Espinoza. No se elige una versión sin confirmación.

## Usuarios y stakeholders

Los usuarios de las soluciones de TrackFlow incluyen equipos de almacén, coordinadores logísticos, personal de devoluciones, agentes de atención, account managers, personal de Personas, equipo de Tecnología y Dirección Ejecutiva. El sitio del Hito 1 está dirigido a marcas de e-commerce interesadas en externalizar su logística; no a consumidores que buscan rastrear un paquete o devolver un producto. [CONTEXT.md](../CONTEXT.md) · [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)

El stakeholder del sitio es Miguel Torres, Director Comercial. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)

## Objetivos de TrackFlow Tech

TrackFlow Tech es la unidad interna encargada de construir los sistemas, integraciones y automatizaciones inteligentes que permitan modernizar la operación de TrackFlow. El equipo trabaja bajo el CTO Andrés Kim según el briefing empresarial. [CONTEXT.md](../CONTEXT.md) · [BRIEFING.md](../BRIEFING.md)

## Problema que resuelve este proyecto

El proyecto transversal convierte los problemas operativos descritos para TrackFlow en entregables de ingeniería por hitos. En el Hito 1, el problema concreto es el sitio corporativo desactualizado y la falta de un canal estructurado para captar y calificar leads empresariales. [docs/briefings/hito1-sitio-web.md](../docs/briefings/hito1-sitio-web.md)

El Hito 2 agrega utilidades TypeScript tipadas para colecciones, búsquedas, agregaciones y validación de solicitudes y transportistas. [docs/hito2-utilidades.md](../docs/hito2-utilidades.md)

## Reto elegido

El reto seleccionado en `company-choice.md` es un **motor de selección de transportista para Última Milla**. La propuesta del autor es ordenar pedidos, considerar destino/ruta y recomendar transportista según criterios como coste, prioridad, categoría de cliente y ranking; también menciona generar una agenda y documentos de despacho. Es una idea de reto, no evidencia de un sistema productivo implementado. [company-choice.md](../company-choice.md)

