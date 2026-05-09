<!--
  ============================================================================
   👋 Recién bajaste de template-jarvis-base.

   Este README es UN ESQUELETO. Reemplazá el contenido con la info real
   de tu proyecto antes de mergear el primer PR contra main.

   Las secciones que aparecen abajo son las que CUALQUIER repo del atelier
   debería tener. Si tu proyecto necesita algo más (ADRs, runbook de oncall,
   etc.), agregalos al final — pero no saques las secciones base.

   Guía completa de los templates del atelier:
   https://github.com/jarvis-atelier/docs/blob/main/starter-templates.md

   Borrá este bloque de comentarios cuando termines de adaptar el README.
  ============================================================================
-->

# `<nombre-del-proyecto>`

> Una línea describiendo qué hace este proyecto y para quién.

---

## Stack

- **Lenguaje:** _(ej: TypeScript / Python / Go / HTML+CSS)_
- **Framework principal:** _(ej: React + Vite / NestJS / Flask / —)_
- **Datos:** _(ej: PostgreSQL via Prisma / SQLite / Redis / —)_
- **Deploy:** _(ej: Railway / Render / Vercel / Cloudflare Pages)_

## Quickstart

```sh
# 1. Cloná el repo
git clone https://github.com/jarvis-atelier/<repo>.git
cd <repo>

# 2. Instalá dependencias
# (reemplazá por el comando real de tu stack)
# Node:    pnpm install
# Python:  pip install -r requirements.txt
# Static:  ninguna

# 3. Configurá variables de entorno
cp .env.example .env  # si aplica

# 4. Levantá local
# (reemplazá por el comando real)
# Node:    pnpm dev
# Python:  flask run
# Static:  open index.html
```

## Tests

```sh
# (reemplazá por el comando real de tu stack)
# Node:    pnpm test
# Python:  pytest
# Static:  —
```

Cobertura mínima requerida por convención del atelier: **80%** en código de negocio (utils, libs, módulos core). UI y scripts de glue quedan a criterio del owner.

## Deploy

Describir cómo se deploya este proyecto:
- A qué entorno (staging, producción)
- Qué pipeline lo dispara (push a `main`, tag de release, manual)
- Qué variables de entorno necesita en producción
- Cómo se hace rollback si algo sale mal

## Owners

- **Owner principal:** @<usuario-github>
- **Backup:** @<usuario-github>
- **Cliente / producto:** _(nombre del cliente, o "producto propio del atelier")_

Para ver dónde encaja este proyecto en el portfolio del atelier, ver el [catálogo central](https://github.com/jarvis-atelier/.github/blob/main/projects/README.md).

## Estado

`active` · `maintenance` · `archived` — _(elegir uno y mantenerlo sincronizado con el topic `status-*` del repo en GitHub)_

## Convenciones

- Issues, PRs, conventional commits, branch protection → ver [CONTRIBUTING.md](CONTRIBUTING.md) (apunta al org-level).
- Reportar problemas de seguridad → ver [SECURITY.md](SECURITY.md).
- Code owners y revisores automáticos → ver [.github/CODEOWNERS](.github/CODEOWNERS).

## Licencia

_(Elegir y dejar UNO):_
- **MIT** — para productos propios del atelier que pueden ser open-source.
- **Propietaria** — para trabajo de cliente. Reemplazar el contenido del archivo `LICENSE` por el texto que el cliente requiera.

Por defecto este template trae `LICENSE` con MIT — adaptalo si corresponde.
