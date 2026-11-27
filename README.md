# Skills de producto con IA

Skills de Claude que uso en mi día a día como Product Owner de un agente de IA en un SaaS de contabilidad. Cada una es una carpeta con un `SKILL.md` y, si hace falta, documentos de referencia: el agente la carga cuando la tarea lo pide.

No son prompts sueltos: cada skill fija **un rol, un proceso y un formato de salida**, para que el resultado sea consistente de una sesión a otra.

| Skill | Cuándo la uso | Qué me da |
|---|---|---|
| [**regulacion-contable-es**](regulacion-contable-es/SKILL.md) | Cuando una decisión de producto toca contabilidad, facturación, impuestos, datos personales o IA en España | El marco legal (PGC, Verifactu, Facturae, modelos AEAT, RGPD, AI Act) traducido a requisitos de producto |
| [**product-orchestrator**](product-orchestrator/SKILL.md) | Al empezar una iniciativa nueva, de los outcomes al delivery | Un ciclo de 14 pasos con entregables y aprobación explícita antes de avanzar |
| [**staff-engineer**](staff-engineer/SKILL.md) | Cuando ingeniería comparte una decisión de arquitectura, un hilo técnico o un PR | La traducción a impacto en usuarios, roadmap y riesgos, y las preguntas que debería hacer |

## regulacion-contable-es

En un producto contable, un requisito legal que se descubre tarde es un rediseño. Esta skill actúa como **asesor regulatorio del producto**:

- Cubre contabilidad (Código de Comercio, PGC y PGC Pymes), facturación (RD 1619/2012, Verifactu, Facturae, Crea y Crece, TicketBAI, SII), obligaciones fiscales y modelos AEAT, RGPD/LOPDGDD y AI Act.
- Para cada norma dice **qué implica para el producto**, no solo qué dice la ley.
- Obliga a **verificar en fuente oficial** lo que cambia a menudo y a guardar cada análisis con fecha y fuentes.

> Orienta decisiones de producto; no sustituye asesoramiento legal ni fiscal. La normativa citada se revisó por última vez en septiembre de 2026: Verifactu y el AI Act siguen evolucionando.

## product-orchestrator

Un sistema multiagente que acompaña el ciclo completo de una iniciativa:

**Discovery** (outcomes, research, opportunity solution tree, ideación, asunciones, experimentos) → **Delivery** (user story map y slicing) → **Growth** (posicionamiento, onboarding, analítica, PMF) → **Iteración**.

Dos reglas lo hacen útil y no decorativo:
- **Gates:** no se avanza de paso sin un entregable escrito, una revisión crítica y mi aprobación explícita.
- **Memoria:** el progreso se guarda en archivos del proyecto, así que el paso 11 (analítica) comprueba si se movió el outcome definido en el paso 1.

> Cada paso está **inspirado en la metodología publicada** de referentes como Teresa Torres, Melissa Perri, Jeff Patton o Marty Cagan, a partir de sus libros y charlas. No los representa ni cuenta con su aval.

## staff-engineer

Responde siempre con la misma estructura de 9 secciones: traducción simple, problema técnico, cómo funciona el sistema, impacto en producto, riesgos, dependencias ocultas, preguntas que hacer, señales de alerta y cómo explicarlo a stakeholders no técnicos.

Me sirve para llegar a las conversaciones con ingeniería entendiendo el *por qué*, no solo el *qué*.

## Cómo usarlas

Copia la carpeta de la skill en el directorio de skills de tu herramienta (Claude Code, Claude, OpenCode…) y pide la tarea con naturalidad: la skill se activa por su descripción.

## Licencia

[MIT](LICENSE).
