# Chapter Skills

Skills de Claude Code compartidas con el Chapter. Cada skill vive en `skills/<nombre>/SKILL.md`.

## Skills disponibles

| Skill | Para qué sirve |
| --- | --- |
| [`commit-message`](skills/commit-message/SKILL.md) | Redacta el mensaje de commit y lo copia al portapapeles. |

---

## commit-message

**Qué hace:** lee los cambios en staging, redacta un mensaje con título imperativo y cuerpo (dónde, qué, por qué), y lo deja en el portapapeles para pegarlo donde prefieras (por ejemplo, el cuadro de Source Control de VS Code).

**Cuándo usarla:** justo antes de hacer un commit, con los archivos ya agregados a staging.

**Cómo acceder (instalar):**

1. Clona este repo.
2. Copia la carpeta `skills/commit-message` a una de estas ubicaciones:
   - Personal, para todos tus proyectos: `~/.claude/skills/`
   - Solo un proyecto: `.claude/skills/` en la raíz del repo

**Cómo usarla:**

1. Agrega a staging los archivos del commit.
2. En Claude Code, escribe `/commit-message` o pide "redacta el mensaje de commit".
3. Revisa el mensaje y pégalo con `Cmd+V` (macOS) o `Ctrl+V`.

**Limitaciones:**

- No escribe dentro del cuadro de Source Control de VS Code: solo copia al portapapeles.
- No hace commit, push ni `git add` por su cuenta. Solo commitea si se lo pides.
- Los archivos nuevos sin seguimiento no aparecen en el diff; avisa de ellos pero no los analiza.
- Decide si dos cambios están relacionados leyendo el diff, así que puede equivocarse. Propone y pregunta.
- La copia al portapapeles usa `pbcopy` (macOS), `clip` (Windows) o `xclip` (Linux). Probada solo en macOS.
- Usa Conventional Commits solo si el repositorio ya lo usa.

---

## Agregar una skill nueva

1. Crea `skills/<nombre-en-kebab-case>/SKILL.md` con `name` y `description` en el frontmatter.
2. Agrégala a la tabla de arriba y documenta: qué hace, cuándo usarla, cómo acceder, cómo usarla y limitaciones.
3. No incluyas datos reales de clientes, cuentas ni credenciales.
