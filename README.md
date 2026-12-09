# Don Dependencio 🧓📦

Skill portable (Claude Code, Codex y OpenCode) que obliga al agente a trabajar como una persona senior:

1. recupera el contexto,
2. mapea las dependencias con **Graphify**,
3. planifica en disco y espera tu aprobación,
4. pide permiso aparte para cambios de dependencias o de esquema de datos,
5. implementa el cambio mínimo con la prueba primero (**Ponytail**),
6. aplica **Modern Web Guidance** en la UI,
7. comprime la salida de terminal con **RTK** y responde en estilo **Caveman**,
8. deja un handoff reanudable,
9. carga por defecto la skill adecuada en cada fase (`investigate-first`, `surgical-patch`, `lean-build`, `safe-refactor`, `migration`, `verify-and-stop`, `ponytail-review`…). Ver "Skills por fase" en [`SKILL.md`](skills/don-dependencio/SKILL.md).

## Instalar la skill

```bash
git clone https://github.com/BitBro404/don-dependencio.git
cd don-dependencio && ./install.sh
```

La copia queda en `~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills` y `~/.config/opencode/skills`. Para instalarla solo en un repo, usa `./install.sh --project`.

## Hacerla obligatoria

Añade a las instrucciones globales de cada agente:

- Claude Code: `~/.claude/CLAUDE.md`
- Codex: `~/.codex/AGENTS.md`
- OpenCode: `~/.config/opencode/AGENTS.md`

```markdown
## Skill obligatoria
En toda tarea de análisis, bug, cambio o revisión de código en un repositorio, carga y sigue la skill `don-dependencio` antes de actuar.
```

## Herramientas obligatorias

| Herramienta | Claude Code | Codex / OpenCode |
|---|---|---|
| [Graphify](https://github.com/Graphify-Labs/graphify) | `uv tool install graphifyy && graphify install` | `graphify install --platform codex` / `graphify install` |
| [RTK](https://github.com/rtk-ai/rtk) | `cargo install --locked --git https://github.com/rtk-ai/rtk rtk && rtk init -g` | ver "Works in your agent" en su README |
| [Caveman](https://github.com/JuliusBrussee/caveman) | `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman` | `npx skills add JuliusBrussee/caveman` |
| [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance) | `claude plugin marketplace add GoogleChrome/modern-web-guidance && claude plugin install modern-web-guidance@googlechrome` | `codex plugin add modern-web-guidance@googlechrome` / `npx skills add GoogleChrome/modern-web-guidance` |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | `claude plugin marketplace add DietrichGebert/ponytail && claude plugin install ponytail@ponytail` | `codex plugin marketplace add DietrichGebert/ponytail && codex plugin add ponytail@ponytail` / `opencode plugin add @dietrichgebert/ponytail` |

Si un agente no puede instalar alguna, la skill le exige aplicar el **sustituto** descrito en [`references/herramientas.md`](skills/don-dependencio/references/herramientas.md): qué debe producir cada herramienta y cómo emularlo con `git`, `rg` y documentación web.
