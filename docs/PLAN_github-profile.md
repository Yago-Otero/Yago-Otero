# Plan: perfil de GitHub de Yago-Otero

## Objetivo y alcance

Crear el README de perfil de GitHub (repo especial `Yago-Otero/Yago-Otero`, público) con:
cabecera, presentación, insignias del stack, trabajo en TICGAL, proyectos destacados,
contacto, tarjetas de estadísticas, serpiente de contribuciones y métricas de `lowlighter/metrics`.
Además, una lista de ajustes manuales del perfil (bio, nombre, contribuciones privadas, repos fijados).

Carpeta local de trabajo: `/home/yago.otero/Documentos/WebProjects/Yago-Otero` (este plan está en `docs/`).

### Qué no cambia

- Ningún otro repo del usuario ni de la organización `ticgal`.
- No se crean tokens, secretos ni ajustes en GitHub desde el agente: los hace el usuario (P5).
- No se hace `git push` ni `gh repo create` desde el agente (regla del `CLAUDE.md` global).

## Decisiones tomadas

- 2026-12-17 · Contenido: README + insignias, tarjetas de estadísticas, serpiente/gráfico de actividad y `lowlighter/metrics` (las cuatro opciones).
- 2026-12-17 · Idioma del README: **inglés**.
- 2026-12-17 · Sobre el usuario: decir que trabaja en TICGAL (enlace https://github.com/ticgal y web de la empresa), proyectos destacados y contacto (LinkedIn/web; **sin email**).
- 2026-12-17 · Se trabaja con plan (`/plan-workflow`).
- 2026-12-17 · Rama: el repo es nuevo y personal y GitHub solo muestra el README de perfil desde la rama por defecto, así que se trabaja en `main` y sin número de ticket (no hay ticket de xes). Es una excepción a la regla de nombres de rama, justificada por este caso.
- 2026-12-17 · Permiso de push: **no aplica**. El repo todavía no existe en GitHub; lo crea y lo sube el usuario en P5.
- 2026-12-17 · Commits sin `Co-Authored-By` ni atribución a Claude (`CLAUDE.md` global).
- 2026-12-17 · Recomendaciones oficiales de Claude Code (code.claude.com/docs): **no consultadas** para este plan, porque el `CLAUDE.md` global prohíbe subagentes y el plan es pequeño. No se presentan como verificadas.
- 2026-12-17 · Estado de partida (comprobado con `gh`): login `Yago-Otero`, sin nombre ni bio, 2 repos públicos (`fields`, PHP; `android-inventory-agent`, Java), y el repo `Yago-Otero/Yago-Otero` no existe.
- 2026-12-17 · P1: LinkedIn https://www.linkedin.com/in/yagooteromartinez/ ; web de TICGAL https://tic.gal ; stack = todas las insignias del plan **menos JavaScript** ; proyectos destacados: gappessentials (público), Gapp y Gapp Xtended (privados, sin enlace) y android-inventory-agent ; sección «Open source contributions» con pluginsGLPI/fields#1382 (único PR externo público fusionado). Los repos privados de TICGAL-Dev no se nombran. `docs/` no se ha commiteado (se decide en P5).
- 2026-12-17 · P5: publicar ahora = sí; `docs/` se sube al repo público (commit `bdb8303 docs: add GitHub profile plan`).
- 2026-12-17 · P2: el gráfico de actividad (github-readme-activity-graph.vercel.app) devuelve 402 DEPLOYMENT_DISABLED; se quita y P2 queda con 3 tarjetas (stats, top-langs, streak). Commit con mensaje `docs: add GitHub stats and streak cards`.

## Estado

- [x] P1 · Repo local y README base · modelo: sonnet · commit 02d1c07
- [x] P2 · Tarjetas de estadísticas y gráfico de actividad · modelo: haiku · deps: P1 · commit d99f01a
- [x] P3 · Workflow de la serpiente · modelo: haiku · deps: P1 · commit 2881d15
- [x] P4 · Workflow de lowlighter/metrics · modelo: sonnet · deps: P1 · commit ad2e8c2
- [~] P5 · Publicación y ajustes manuales (lo hace el usuario) · modelo: haiku · deps: P2, P3, P4
- [ ] P6 · Traducciones · modelo: haiku · deps: P5

## Al terminar cada punto

1. Marcar el punto `[x]` en Estado, con el hash del commit.
2. Comprobar su criterio de hecho; si no se cumple, parar y dar la salida exacta.
3. Regla de continuación: seguir en la misma sesión solo si el siguiente punto es del mismo modelo, o si es Haiku y la sesión es Sonnet/Opus (con un subagente Haiku), y sin pasar de 5 puntos por sesión. Si no, parar y dar el prompt de clear («Escriba `/clear` y envíe este mensaje:», `/model <modelo>` si cambia, y el bloque con ruta del plan, siguiente punto, modelo, «usa la skill plan-workflow», reglas de CLAUDE.md, sin push).
4. Parar también antes de P5, que tiene paradas obligadas.

---

## P1 · Repo local y README base

- **Modelo recomendado:** Sonnet 5.5. Hay que redactar un texto en inglés sobre el usuario y elegir las insignias con criterio.
- **Dependencias:** ninguna.
- **Archivos:** crea `README.md` y `.gitignore` (vacío o mínimo). No toca `docs/` salvo este plan.
- **Pasos:**
  1. **Parada (AskUserQuestion):** pedir la URL de LinkedIn o de la web personal y la web de TICGAL que se enlaza (propuesta: https://tic.gal). Preguntar qué proyectos destacar entre los repos públicos de `ticgal` (listarlos antes con `gh repo list ticgal --visibility public --limit 50 --json name,description,stargazerCount`), p. ej. `fields`, `gappextended` si es público, o el `android-inventory-agent`.
  2. `git init -b main` en la carpeta del proyecto y comprobar que `git config user.email` es el del usuario (sin imprimirlo en informes públicos).
  3. Escribir `README.md` en inglés, en este orden:
     - Cabecera con `capsule-render` (`https://capsule-render.vercel.app/api?type=waving&height=180&text=Hi,%20I'm%20Yago&fontAlignY=35&color=gradient`) y una línea animada con `readme-typing-svg` (`https://readme-typing-svg.demolab.com?lines=...`) con 2 o 3 frases (Flutter apps · GLPI plugins · TICGAL).
     - Sección «About me»: 3 a 5 viñetas (desarrollador en TICGAL; apps móviles en Flutter; plugins de GLPI en PHP; ubicación Galicia, opcional).
     - Sección «Tech stack»: insignias de shields.io (`style=for-the-badge`, `logo=<simpleicons>`) para Flutter, Dart, PHP, GLPI (sin logo oficial: insignia de texto), MySQL, JavaScript, Java/Kotlin, Linux, Git y Podman. Solo las que el usuario use de verdad: confirmar la lista en la parada del paso 1 si hay dudas.
     - Sección «Featured projects»: tabla o lista con los repos elegidos (enlace, una línea y su lenguaje). Para proyectos privados, solo nombre y descripción, sin enlace.
     - Marcadores vacíos para los puntos siguientes: `<!-- STATS -->`, `<!-- SNAKE -->`, `<!-- METRICS -->`.
     - Sección «Connect»: insignias de LinkedIn/web. Sin email.
  4. Ver el README renderizado sin publicarlo: `gh markdown-preview` si está instalado; si no, `pandoc README.md -o /tmp/claude-1002/.../preview.html` en el scratchpad, o revisar el Markdown a mano.
- **Criterio de hecho:** `README.md` existe, está en inglés, no contiene emails (`grep -Ei '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' README.md` no devuelve nada), tiene los tres marcadores y todas las URL de imágenes responden 200 (`curl -s -o /dev/null -w '%{http_code}'`).
- **Commit:** `docs: add profile README with header, about, stack and projects`

## P2 · Tarjetas de estadísticas y gráfico de actividad

- **Modelo recomendado:** Haiku 5.5. Es mecánico: pegar URLs con parámetros fijos.
- **Dependencias:** P1.
- **Archivos:** solo `README.md` (sustituir `<!-- STATS -->`).
- **Pasos:**
  1. Sustituir `<!-- STATS -->` por una sección «GitHub stats» con, centradas en un `<p align="center">`:
     - `https://github-readme-stats.vercel.app/api?username=Yago-Otero&show_icons=true&count_private=true&include_all_commits=true&theme=tokyonight&hide_border=true`
     - `https://github-readme-stats.vercel.app/api/top-langs/?username=Yago-Otero&layout=compact&theme=tokyonight&hide_border=true`
     - `https://streak-stats.demolab.com?user=Yago-Otero&theme=tokyonight&hide_border=true`
     - `https://github-readme-activity-graph.vercel.app/graph?username=Yago-Otero&theme=tokyo-night&hide_border=true`
  2. Todas con el mismo tema (`tokyonight`) para que combinen. Cada imagen con `alt` en inglés.
  3. Añadir un comentario HTML en el README: si la instancia pública de `github-readme-stats` da error 503 o límite de peticiones, la alternativa es desplegar una instancia propia en Vercel (documentado en el repo `anuraghazra/github-readme-stats`). No desplegar nada ahora.
- **Criterio de hecho:** las 4 URLs responden 200 con `curl` y el marcador `<!-- STATS -->` ya no está.
- **Commit:** `docs: add GitHub stats, streak and activity graph cards`

## P3 · Workflow de la serpiente

- **Modelo recomendado:** Haiku 5.5. Es un workflow estándar copiado de la documentación de `Platane/snk`.
- **Dependencias:** P1.
- **Archivos:** crea `.github/workflows/snake.yml`; edita `README.md` (sustituir `<!-- SNAKE -->`).
- **Pasos:**
  1. Crear `.github/workflows/snake.yml` con: `on: schedule: cron "0 0 * * *"`, `workflow_dispatch` y `push` a `main`; `permissions: contents: write`; un job con `Platane/snk@v3` (`github_user_name: ${{ github.repository_owner }}`, outputs `dist/github-snake.svg` y `dist/github-snake-dark.svg?palette=github-dark`) y `crazy-max/ghaction-github-pages@v5 (v4 en el plan original; v5.1.0 es la vigente, comprobada con gh)` publicando `dist` en la rama `output` (`env: GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`). Comprobar las versiones vigentes en el README de `Platane/snk` antes de fijarlas.
  2. En el README, sustituir `<!-- SNAKE -->` por un `<picture>` con `source media="(prefers-color-scheme: dark)"` apuntando a `https://raw.githubusercontent.com/Yago-Otero/Yago-Otero/output/github-snake-dark.svg` y un `img` a `.../output/github-snake.svg`.
  3. Validar la sintaxis del YAML: `python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" .github/workflows/snake.yml` (o `actionlint` si está instalado).
- **Criterio de hecho:** el YAML se valida sin errores y el README tiene el `<picture>`. La imagen no se verá hasta que el workflow corra en P5: es lo esperado.
- **Commit:** `ci: add daily contribution snake workflow`

## P4 · Workflow de lowlighter/metrics

- **Modelo recomendado:** Sonnet 5.5. Hay que elegir plugins y opciones de `metrics` con criterio, y un error de configuración no se ve hasta que corre en GitHub.
- **Dependencias:** P1.
- **Archivos:** crea `.github/workflows/metrics.yml`; edita `README.md` (sustituir `<!-- METRICS -->`).
- **Pasos:**
  1. Leer la documentación vigente de `lowlighter/metrics` (README y `action.yml`) con WebFetch, sin subagentes.
  2. Crear `.github/workflows/metrics.yml`: `schedule` diario (`0 3 * * *`), `workflow_dispatch` y `push` a `main`, y `permissions: contents: write`. Un paso `lowlighter/metrics@latest` con `token: ${{ secrets.METRICS_TOKEN }}`, `user: Yago-Otero`, `template: classic`, `base: header, activity, community, repositories, metadata` y `config_timezone: Europe/Madrid`, y estos plugins: `plugin_isocalendar` (`duration: full-year`), `plugin_languages` (`details: bytes-size, percentage`, `indepth: no` para no gastar minutos), `plugin_habits` (`charts: yes`, `facts: yes`) y `plugin_achievements` (`display: compact`, `secrets: yes`). Salida: `filename: metrics.svg`, commiteada en `main`.
  3. En el README, sustituir `<!-- METRICS -->` por un `<details><summary>More metrics</summary>` con `<img src="metrics.svg">`, para que no alargue la portada.
  4. Validar el YAML como en P3.
  5. Escribir en este plan, dentro de P5, los permisos exactos del token que pide la documentación (classic PAT: `repo` para contar repos privados y `read:user`; o fine-grained con acceso de solo lectura).
- **Criterio de hecho:** el YAML se valida, el README tiene el bloque `<details>`, y P5 lista los permisos del token sacados de la documentación.
- **Commit:** `ci: add lowlighter/metrics workflow`

## P5 · Publicación y ajustes manuales (lo hace el usuario)

- **Modelo recomendado:** Haiku 5.5. Son comandos y una lista de comprobación.
- **Dependencias:** P2, P3, P4.
- **Archivos:** ninguno (salvo marcar Estado en este plan).
- **Pasos (parada obligada antes de cada bloque, con AskUserQuestion):**
  1. El agente da los comandos y **el usuario los ejecuta**:
     `cd /home/yago.otero/Documentos/WebProjects/Yago-Otero && gh repo create Yago-Otero --public --source . --push`
     ¿Se sube `docs/PLAN_github-profile.md`? Preguntarlo; si no, añadir `docs/` a `.gitignore` y sacarlo del historial antes de subir (`git rm -r --cached docs` + commit, o reescribir el commit si aún no se ha subido).
  2. El usuario crea el token. **Permisos según la documentación de `lowlighter/metrics` (v3.34, `setup/action.md` y README de los plugins):** un PAT **sin ningún scope** ya sirve (los cuatro plugins usados son «scopeless»). Scopes opcionales: `repo` para contar repos y actividad privados (con `read:user` para algunas métricas privadas) y `read:org` para métricas de organizaciones (p. ej. `ticgal`). Recomendación: classic PAT con `repo` + `read:user` + `read:org`, o fine-grained de solo lectura; y activar «Include private contributions on my profile» (paso 4). Mínimo privilegio: si no se quieren datos privados, sin scopes.
     Después lo guarda como secreto: `gh secret set METRICS_TOKEN -R Yago-Otero/Yago-Otero` (lo pide por stdin; el agente no lo ve).
  3. Lanzar los workflows (con permiso explícito; si no, se dan los comandos): `gh workflow run snake.yml -R Yago-Otero/Yago-Otero` y `gh workflow run metrics.yml -R Yago-Otero/Yago-Otero`, y seguirlos con `gh run list -R Yago-Otero/Yago-Otero`.
  4. Lista de ajustes manuales para el usuario en github.com/settings/profile: nombre, bio (propuesta en inglés de una línea), empresa `@ticgal`, ubicación, enlace a LinkedIn, **«Include private contributions on my profile»** activado y fijar 4–6 repos.
- **Criterio de hecho:** github.com/Yago-Otero enseña el README; `gh run list` muestra los dos workflows en `completed success`; la rama `output` contiene los SVG de la serpiente y `metrics.svg` existe en `main`.
- **Commit:** ninguno, salvo el ajuste de `.gitignore` del paso 1 si hace falta: `chore: ignore local planning docs`.

## P6 · Traducciones

- **Modelo recomendado:** Haiku 5.5. Es mecánico.
- **Dependencias:** P5.
- **Pasos:** buscar `localazy.json`/`.localazy.json` o referencias a `localazy`. Previsto: **no aplica** (repo de perfil sin Localazy). Marcarlo así en Estado.
- **Criterio de hecho:** el punto consta como «no aplica».
- **Commit:** ninguno.

---

## Preguntas abiertas

- URL de LinkedIn/web y proyectos destacados concretos: se preguntan al empezar P1.
- Si `docs/` (este plan) se sube al repo público o se queda solo en local: se pregunta en P5.

## Cierre

- Pendientes a propósito: ninguno previsto.
- Push: lo hace siempre el usuario (`gh repo create ... --push` en P5, y después `git push` en la carpeta del proyecto para cambios futuros). El agente no hace push.
