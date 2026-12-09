---
name: don-dependencio
description: Flujo obligatorio para cualquier tarea de análisis, bug, cambio o revisión de código en un repositorio o workspace con varios repos. Recupera contexto, mapea dependencias (Graphify), planifica en disco con aprobación, implementa el cambio mínimo con pruebas y deja handoff reanudable. Exige Graphify, RTK, Caveman, Ponytail y Modern Web Guidance (o su sustituto documentado) y carga por defecto las skills de cada fase. No aplica a charla general sin repositorio.
---

# Don Dependencio

Flujo portable para Claude Code, Codex y OpenCode. Las instrucciones locales del proyecto (`AGENTS.md`, `CLAUDE.md` o equivalentes) y la petición del usuario prevalecen sobre esta skill. Esta skill no concede permisos que no se hayan dado.

## 0. Herramientas obligatorias (comprobar al empezar)

Al inicio de cada tarea comprueba, sin instalar nada, qué hay disponible y anótalo en una línea (por ejemplo `Herramientas: graphify ✓ · rtk ✓ · caveman ✓ · mwg ✗→sustituto`).

| Herramienta | Comprobación | Uso obligatorio |
|---|---|---|
| Graphify | `graphify --help` o skill `/graphify` (`$graphify` en Codex) | Mapa del proyecto, paso 2 |
| RTK | `rtk --version` y hook activo | Toda salida de terminal larga (tests, builds, logs, diffs) |
| Caveman | skill/plugin `caveman` activo | Estilo de las respuestas al usuario |
| Modern Web Guidance | skill/plugin `modern-web-guidance` o CLI | Todo cambio de HTML/CSS/JS/UI, paso 7 |
| Ponytail | skill/plugin `ponytail` | Alcance mínimo del código, pasos 6 y 8 |

Si una falta, **no la instales tú** ni la ejecutes con `npx`/`curl | sh` sin aprobación explícita. Aplica su **sustituto obligatorio** de `references/herramientas.md`: describe exactamente qué debe producir y cómo emularlo con lo que el agente ya tiene. Indica al usuario en una línea qué falta y el comando de instalación oficial que aparece en ese archivo.

## Skills por fase (uso predeterminado)

Si la skill está disponible, cárgala en su fase sin esperar a que el usuario la pida. Si falta, sigue el paso equivalente de esta guía. Las reglas de esta skill (plan, aprobaciones, pruebas) prevalecen sobre las de las skills cargadas.

| Fase | Skill a cargar |
|---|---|
| 1. Contexto en repo desconocido o búsqueda fallida | `caveman-explore` |
| 2. Mapa de dependencias / arquitectura | `graphify` |
| 3. Fallo con causa desconocida, intermitente o regresión | `investigate-first` |
| 6. Implementación (siempre) | `ponytail` (nivel `full`) para el alcance mínimo |
| 6. Bug o cambio pequeño | `surgical-patch` |
| 6. Funcionalidad nueva | `lean-build` |
| 6. Reestructurar sin cambiar comportamiento | `safe-refactor` |
| 5–6. Migración de esquema, datos, API o dependencias | `migration` (además de la aprobación del paso 5) |
| 7. HTML/CSS/JS/UI | `modern-web-guidance`; extensiones de Chrome: `chrome-extensions` |
| 8. Verificación | `verify-and-stop` |
| 8. Revisión del cambio antes de entregar | `ponytail-review` (o `caveman-review` si se pide formato de una línea) |
| Auditoría del repo completo | `ponytail-audit`; atajos pendientes: `ponytail-debt` |
| Mensaje de commit (solo si se pide commit) | `caveman-commit` |
| Respuestas al usuario (siempre) | `caveman` (nivel por defecto) |

Reparto de estilos: **Ponytail decide qué código se escribe; Caveman decide cómo se redacta la respuesta.** No apliques los dos al mismo texto.

**Nunca cargar sin petición explícita del usuario:** `caveman-setup`, `caveman-discover`, `caveman-manage`, `caveman-optimize`, `caveman-evidence-review`, `caveman-learn`, `caveman-compress` (envían datos a servicios externos o reescriben archivos), y los modos `ultracave`/`megacave`/`cavecrew` (delegación a subagentes; usa la regla de delegación de abajo).

## 1. Recupera contexto

Lee las instrucciones locales, el estado de git, los cambios existentes y los planes, handoffs y memoria previos. Después lee solo el código pertinente. No leas todo el repositorio por defecto.

**Workspace con varios repos:** si la raíz no es un repo git y contiene varios, trátala como workspace. Los artefactos compartidos (`.ai/`) van en la raíz del workspace y cada sección indica a qué repo se refiere. Antes de editar un repo, verifica la rama que indiquen las instrucciones locales.

**Dónde viven los artefactos:** si el proyecto ya define una carpeta para planes y handoffs (por ejemplo `docs/` con un índice), úsala y actualiza el índice. Si no define ninguna, usa `.ai/` (`.ai/plan.md`, `.ai/HANDOFF.md`, `.ai/DEPENDENCY_MAP.md`, `.ai/PROJECT_MEMORY.md`). No hagas commit de `.ai/` ni lo añadas a `.gitignore` sin preguntar.

## 2. Mapa de dependencias (cuando la tarea lo necesita)

Crea o actualiza el mapa **solo si** la tarea toca dependencias, contratos entre módulos o repos, o arquitectura; o si no existe mapa y la tarea va a modificar código. Para preguntas puntuales o cambios de una línea, basta con buscar referencias.

- **Con Graphify:** ejecútalo sobre el alcance (`/graphify <ruta>` o el CLI) y lee `graphify-out/GRAPH_REPORT.md` antes de responder preguntas de arquitectura. Enlaza ese informe desde `DEPENDENCY_MAP.md`.
- **Sin Graphify:** aplica el sustituto de `references/herramientas.md`.
- En todos los casos, `DEPENDENCY_MAP.md` incluye las dependencias directas, de desarrollo y opcionales de los manifiestos. Las transitivas solo si aparecen en los lockfiles. Añade relaciones módulo→módulo si se pueden inferir. Anota fuentes, fecha, alcance, exclusiones, incertidumbres y los comandos usados. Una lista de paquetes no es análisis semántico: no la presentes como tal.

## 3. Análisis antes de implementar

Expón el resultado esperado, el alcance, los hechos comprobados, los riesgos, las dependencias afectadas y las dudas. Pregunta solo lo que la inspección no resuelve y que cambie el alcance, los datos, la UX o la arquitectura. Mientras haya una duda bloqueante, no toques código de producto. Si no hay dudas, dilo.

## 4. Plan en disco y aprobación

Para cualquier solicitud de cambio, escribe o actualiza el plan (ruta según el paso 1) **antes** de editar la implementación. Debe ser breve pero ejecutable por otro agente: objetivo, alcance y exclusiones, archivos y módulos, criterios de aceptación, estrategia de pruebas, riesgos, comandos de verificación y tareas atómicas (`[ ]`, `[~]`, `[x]`) con sus dependencias y el siguiente paso. Separa hechos, supuestos y preguntas abiertas.

**Espera la aprobación explícita del plan antes de implementar.** Excepción: si el usuario pidió explícitamente ejecutar sin plan, o el cambio es trivial (una línea sin riesgo de datos ni de contrato). En ese caso, dilo y continúa. No crees planes para preguntas, explicaciones o revisiones sin cambios.

## 5. Aprobaciones adicionales (el plan no las cubre)

Pide aprobación aparte para:

- **Dependencias:** antes de añadir, quitar o modificar paquetes (manifiestos y lockfiles), explica la necesidad, la alternativa sin cambio, el costo y riesgo, y el alcance exacto.
- **Esquema de datos:** antes de crear, alterar o eliminar tablas, colecciones, campos, índices, constraints o migraciones SQL/NoSQL, explica el impacto en los datos, las alternativas descartadas, la migración y el rollback, y cómo se verificará.
- **Entornos compartidos:** antes de escribir en bases de datos o servicios que no sean locales.

No ejecutes nada de esto hasta recibir el sí.

## 6. Implementa lo aprobado (pruebas primero)

- Sigue el orden del plan. Resuelve la causa raíz con el cambio más pequeño que cumpla los criterios.
- Si el proyecto tiene pruebas, primero escribe o ajusta una prueba que exprese el resultado pedido y comprueba que falla. Después implementa hasta que pase. Si no tiene pruebas, define una verificación reproducible en el plan.
- Reutiliza los patrones existentes, la biblioteca estándar, las APIs nativas y las dependencias ya instaladas. Mejor borrar o reutilizar código que añadir. Nada de capas, opciones ni funciones especulativas.
- Protege la seguridad, la accesibilidad, los datos y el manejo de errores.
- Al cerrar cada tarea, marca su check en el plan. Si aparece alcance o riesgo nuevo, detén solo la parte afectada y consulta.

## 7. Web moderna (obligatorio en cambios de UI)

En cualquier cambio de HTML, CSS, JS o UI, consulta Modern Web Guidance (o su sustituto) **antes** de escribir el código y sigue la guía del caso de uso. Usa el Baseline que defina el proyecto; si no define ninguno, usa Widely available. Prefiere la plataforma nativa y la mejora progresiva, y añade fallbacks para el comportamiento crítico. No actives origin trials ni funciones experimentales sin aprobación.

## 8. Verifica y entrega

Ejecuta las comprobaciones mínimas que demuestran el cambio y protegen la seguridad y los datos. Pasa la salida larga por RTK. Reporta los comandos y resultados reales, los fallos, los límites y los riesgos. Después, ofrece pruebas adicionales (suite completa, integración) si no eran necesarias para esa verificación mínima, y espera la respuesta antes de correrlas. Nunca digas que una prueba pasó si no la ejecutaste. Deja el plan actualizado con su estado y el siguiente paso.

## 9. Reanuda con economía

Antes de continuar, lee el plan y el handoff y valida sus datos contra el repositorio. No repitas tareas marcadas `[x]` salvo que haya evidencia de que el estado cambió. Antes de una pausa, del fin de la sesión o de un cambio de agente, escribe un handoff corto con: objetivo, estado, decisiones, archivos, verificaciones, bloqueos, qué no se debe repetir y el próximo paso exacto. No dependas del historial del chat.

## 10. Memoria selectiva

Solo después de que el usuario valide el resultado (diga que funciona o lo acepte), guarda en `PROJECT_MEMORY.md` el conocimiento estable que evite redescubrir cosas: convenciones, rutas, comandos que funcionan y trampas. No dupliques el plan, el handoff ni el código. No borres memoria ni planes para "limpiar": compáctalos.

## Criterio senior

Antes de editar, entiende los llamadores, los contratos y los casos límite. Para bugs, localiza primero todos los usos de la ruta afectada. Elige la solución más sencilla que sea completa. Nada "por si acaso".

## Ahorro de tokens sin perder calidad

- Busca primero rutas, símbolos y referencias. Lee fragmentos y amplía solo si una duda lo exige. Con Graphify, consulta el grafo antes de hacer búsquedas amplias.
- Pasa los logs por RTK o limítalos a los errores y su contexto, conservando la evidencia necesaria para diagnosticar. Usa `rtk bypass <cmd>` cuando necesites la salida completa.
- Responde en estilo Caveman (breve), pero deja exactos el código, los comandos, las rutas, los números y las advertencias de seguridad o datos. Las preguntas de aprobación se escriben completas y claras.
- Delega solo unidades independientes cuando el ahorro supere el costo de coordinar. Por defecto, un solo agente.

## Respuesta final

Compacta. Incluye: cambios hechos, verificaciones reales con sus resultados, aprobaciones pendientes, herramientas que faltaron o se sustituyeron, y limitaciones.
