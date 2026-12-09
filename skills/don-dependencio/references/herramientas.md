# Herramientas obligatorias: instalación oficial y sustitutos

Cada herramienta tiene un **contrato**: lo que debe producir. Si el agente no puede instalarla (no hay soporte, faltan permisos o no hay red), aplica el **sustituto**, que cumple el mismo contrato con lo que ya tiene. Si usas un sustituto, dilo en la respuesta final.

No instales nada sin la aprobación del usuario. Usa solo las fuentes oficiales de abajo: hay forks y paquetes con nombres parecidos.

---

## Graphify: mapa del proyecto como grafo consultable

- **Fuente oficial:** https://github.com/Graphify-Labs/graphify. El paquete de PyPI es `graphifyy` (con doble y); el resto de paquetes `graphify*` no son oficiales.
- **Instalación:** `uv tool install graphifyy` (o `pipx install graphifyy`), y después:
  - Claude Code: `graphify install`
  - Codex: `graphify install --platform codex` (se invoca con `$graphify`)
  - OpenCode y otros: `graphify install` detecta el agente; consulta "pick your platform" en el README.
- **Uso:** `/graphify .` genera `graphify-out/GRAPH_REPORT.md`. El código se analiza en local con tree-sitter; los documentos e imágenes sí se envían al modelo.

**Contrato:** un informe que permita responder sin releer el repo: módulos y sus responsabilidades, quién importa o llama a quién, puntos de entrada, contratos entre repos (APIs, eventos, tablas compartidas) y nodos críticos (muy referenciados).

**Sustituto (sin Graphify):**
1. Lista los archivos con `git ls-files` (o `rg --files`), excluyendo vendor, build y lockfiles.
2. Extrae las importaciones con `rg` según el lenguaje (`^import|^from .* import` en Python, `import .* from|require\(` en JS/TS, `^use ` en Rust, `import` en Java/Kotlin, `require|include` en PHP).
3. Agrupa por carpeta o paquete y escribe en `DEPENDENCY_MAP.md` un árbol indentado `módulo → depende de`, con los 10 módulos más referenciados y los puntos de entrada (main, rutas, comandos, workers).
4. Marca cada relación como `[import]` (comprobada con búsqueda) o `[inferida]`. No afirmes llamadas en tiempo de ejecución que no hayas visto.
5. Anota el comando exacto y la fecha para poder regenerarlo.

---

## RTK: comprimir la salida de terminal

- **Fuente oficial:** https://github.com/rtk-ai/rtk. Ojo: en crates.io hay otro `rtk` sin relación.
- **Instalación:** `brew install rtk`, o `cargo install --locked --git https://github.com/rtk-ai/rtk rtk`, o el script de instalación del README.
- **Activación:**
  - Claude Code: `rtk init -g` y reiniciar.
  - Otros agentes: ver "Works in your agent" en el README.
- **Comprobación:** `rtk --version` y `rtk gain`. Para ver la salida completa: `rtk bypass <cmd>`.

**Contrato:** que el agente lea resúmenes de tests, builds, diffs y logs, no miles de líneas, sin perder errores, fallos ni rutas.

**Sustituto (sin RTK):**
- Tests y builds: modo silencioso del runner (`-q`, `--reporter=dot`, `--silent`) y filtrado de fallos con `| tail -n 60` o `rg -n "FAIL|Error|error:|panic|Traceback" -A5`.
- Git: `git status -sb`, `git diff --stat` antes de `git diff -- <archivo>`, `git log --oneline -20`.
- Listados y búsquedas: limita la salida (`| head -n 100`) y usa `rg -l` antes de `rg -n`.
- Si un resumen oculta la causa de un fallo, vuelve a ejecutar sin filtro: la evidencia gana al ahorro.

---

## Caveman: respuestas breves

- **Fuente oficial:** https://github.com/JuliusBrussee/caveman
- **Instalación (solo la parte de estilo):**
  - Claude Code: `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman`
  - Codex y OpenCode: `npx skills add JuliusBrussee/caveman`; en Codex se invoca con `$caveman`.
- **Aviso:** el instalador completo (`install.sh`, `caveman setup`) añade además un proxy de API, un modelo local, "Auto" (que elige el modelo y requiere cuenta) y otros cambios. **No lo actives** sin aprobación aparte del usuario: altera el tráfico y la privacidad.

**Contrato:** respuestas mínimas que conservan todo el significado técnico.

**Sustituto (sin Caveman):**
- Sin saludos, relleno, ni repetir la pregunta o lo que ya está en el plan.
- Frases cortas o viñetas. Primero el resultado, luego la evidencia.
- Exactos siempre: código, comandos, rutas, números, errores y advertencias de seguridad o datos.
- Las preguntas de aprobación (dependencias, esquema, datos) se escriben completas y claras, nunca en jerga.

---

## Modern Web Guidance (Google Chrome): web moderna con Baseline

- **Fuente oficial:** https://developer.chrome.com/docs/modern-web-guidance y https://github.com/GoogleChrome/modern-web-guidance
- **Instalación:**
  - Cualquier agente: `npx modern-web-guidance@latest install`
  - Claude Code: `claude plugin marketplace add GoogleChrome/modern-web-guidance && claude plugin install modern-web-guidance@googlechrome`
  - Codex: `codex plugin marketplace add GoogleChrome/modern-web-guidance && codex plugin add modern-web-guidance@googlechrome`
  - OpenCode y otros: `npx skills add GoogleChrome/modern-web-guidance`
- **Baseline:** se define en `AGENTS.md`/`CLAUDE.md` del proyecto. Si no se define, Widely available.

**Contrato:** antes de escribir HTML, CSS o JS, elegir la solución nativa recomendada, comprobar su soporte Baseline y añadir un fallback si no es Widely available.

**Sustituto (sin MWG):**
1. Busca el caso de uso en la documentación accesible (developer.chrome.com, web.dev, MDN) y comprueba su estado Baseline en MDN o web-features. No lo des por sabido de memoria.
2. Prefiere HTML semántico y elementos nativos (`<dialog>`, `popover`, `<details>`, validación de formularios), CSS moderno (container queries, `:has()`, nesting, `@layer`) y APIs nativas antes que librerías, siempre que estén en el Baseline objetivo.
3. Mejora progresiva: el contenido y las acciones críticas funcionan sin JS o con un fallback; detecta capacidades con `@supports` o comprobando la API en JS; carga los polyfills solo cuando falte la función.
4. Accesibilidad: roles y nombres accesibles, foco visible y gestionado, contraste suficiente, `prefers-reduced-motion`.
5. Rendimiento: imágenes con dimensiones y `loading="lazy"`, nada de JS que bloquee el render, y evitar saltos de layout.
6. Anota en el plan qué features usaste y su estado Baseline.

---

## Ponytail: el cambio mínimo que resuelve la tarea

- **Fuente oficial:** https://github.com/DietrichGebert/ponytail (npm: `@dietrichgebert/ponytail`)
- **Instalación (plugin, reglas en cada turno):**
  - Claude Code: `/plugin marketplace add DietrichGebert/ponytail` y `/plugin install ponytail@ponytail`
  - Codex: `codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail`; después aceptar sus hooks en `/hooks`.
  - OpenCode: `opencode plugin add @dietrichgebert/ponytail`
  - Solo skills, cualquier agente: `npx skills add DietrichGebert/ponytail -g --skill '*'`
- Los hooks necesitan `node` en el PATH.

**Contrato:** escribir solo lo que la tarea necesita reutilizando lo que ya existe, sin recortar validación, manejo de errores, seguridad ni accesibilidad; revisar el cambio leyendo también el código que toca.

**Sustituto (sin Ponytail):**
1. Antes de escribir, busca en el repo un componente, función o API nativa que ya lo resuelva.
2. Nada de dependencias, capas, opciones ni abstracciones que la tarea no pida.
3. Si dejas un atajo consciente, márcalo con un comentario `shortcut:` explicando el límite.
4. Al revisar, lee los llamadores del código cambiado, no solo el diff.
