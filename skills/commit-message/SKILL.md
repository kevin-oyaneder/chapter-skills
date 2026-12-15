---
name: commit-message
description: Redacta mensajes de commit claros con título imperativo, y cuerpo con dónde, qué y por qué, y los copia al portapapeles. Se usa cuando el usuario va a hacer un commit o pide un mensaje de commit. No hace commit por su cuenta. Respeta Conventional Commits solo si el repositorio ya lo usa.
allowed-tools: Bash(git status *), Bash(git diff *), Bash(git log *), Bash(LC_ALL=en_US.UTF-8 pbcopy *), Bash(clip *), Bash(xclip *)
---

# Mensaje de commit

Esta skill redacta el mensaje y lo deja en el portapapeles. No ejecuta `git commit` ni `git add` salvo que el usuario lo pida de forma explícita.

## Pasos

1. Ejecuta `git status --short` para ver qué está en staging, qué está modificado sin agregar y qué archivos son nuevos.
2. Basa el mensaje solo en lo que está en staging (`git diff --staged`).
   - Si no hay nada en staging, no adivines: lista los cambios pendientes y pregunta cuáles quiere incluir. No ejecutes `git add`.
   - Menciona al final los cambios que quedan fuera del commit (modificados sin agregar y archivos nuevos).
3. Si el staging mezcla cambios sin relación, no fuerces un solo mensaje:
   - Avisa que conviene dividirlo.
   - Propone la agrupación (qué archivos van juntos).
   - Redacta un mensaje por grupo, indica el orden y copia al portapapeles solo el del grupo que el usuario elija.
4. Revisa `git log -10 --oneline` para detectar el estilo del repositorio. Si los commits previos siguen Conventional Commits (`feat:`, `fix:`...), úsalo. Si no, no agregues prefijo.
5. Redacta el mensaje con la estructura de abajo y muéstralo en un único bloque de código, sin texto adicional dentro.
6. Cópialo al portapapeles según el sistema operativo, pasando el mensaje por heredoc:
   - macOS: `LC_ALL=en_US.UTF-8 pbcopy <<'EOF' ... EOF`. Sin ese prefijo las tildes y la ñ se corrompen (`ó` queda como `√≥`).
   - Windows (Git Bash): `clip <<'EOF' ... EOF`
   - Linux: `xclip -selection clipboard <<'EOF' ... EOF`
7. Avisa que quedó copiado y que puede pegarlo donde prefiera. Ofrece hacer el commit solo si el usuario lo pide.

## Estructura

- **Título**: qué cambió, en imperativo, sin punto final. Apunta a 50 caracteres y nunca superes 72.
- **Línea en blanco** entre título y cuerpo.
- **Cuerpo** (omítelo si el cambio es trivial), líneas de hasta 72 caracteres:
  - Dónde: módulos o archivos afectados, incluidos los tests.
  - Qué: el cambio concreto.
  - Por qué: el motivo.
- **Cambio incompatible**: con Conventional Commits, agrega `!` tras el tipo o un pie `BREAKING CHANGE: ...`.

## Reglas

- Nunca hagas commit, push ni `git add` sin que el usuario lo pida.
- Un cambio con varios archivos del mismo propósito (modelo, mapper y spec del mismo caso) es un solo commit.
- Un archivo con dos cambios sin relación se divide con `git add -p`, que ejecuta el usuario.
- El mensaje debe entenderse sin abrir enlaces ni tickets.
- No describas el código línea por línea.
- No incluyas datos reales de clientes, cuentas, tokens ni credenciales.

## Ejemplo

```
Agregar filtro por estado al listado de reportes

Dónde: report-list.component.ts, get-reports.usecase.ts y sus specs.
Qué: permite filtrar por READY, PENDING o FAILED.
Por qué: operaciones necesita ubicar rápido los reportes fallidos.
```
