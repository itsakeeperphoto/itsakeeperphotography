# 20 — Estado actual

> Foto operativa al cierre de la sesión. Si contradice otro documento, este
> manda.

**Última actualización:** 2026-12-26

**Actualizado por:** Claude Code / Claude Opus 5.6

**Rama:** cambios subidos por GitHub web hacia `main`

**Commit base:** `09003d8` — `Add files via upload` (build fallido; ver abajo)
**Remoto oficial:** `origin` → `https://github.com/itsakeeperphoto/itsakeeperphotography.git`

**Estado Git:** este documento viaja en la misma subida que la actualización de
TinaCMS. El agente no hizo push.

---

## Siguiente paso concreto

Confirmar que el deploy de Netlify pasa y probar en producción `/admin/`: entrar
con una cuenta editora de TinaCloud, guardar un cambio mínimo y comprobar el
commit. Después, continuar con las comprobaciones previas:

William puede hacer push de los commits locales. Después del deploy, verificar
la FAQ de `/pasco-wa-photographer/` en desktop ancho y continuar la comprobación
post-deploy de headers `X-Robots-Tag` e indexación descrita en ADR-070.

## Actualización de TinaCMS (2026-12-26)

- TinaCloud rechaza el login de sitios con TinaCMS anterior a 3.12. Se subió a
  `tinacms` 3.15.4, `@tinacms/cli` 4.0.7 y `@tinacms/astro` 0.8.1 (ADR-071).
- `09003d8` subió por error archivos preparados desde la copia antigua
  `williammelo533/itsakeeper-astro`: revirtió scripts de `package.json`, el
  schema de `tina-lock.json` y `docs/context`. Se restauraron desde `82c2822`.
- QA con Node 22 y entorno release de Netlify: `validate:tina`, Tina local, Astro
  con adaptador Netlify, headers y `validate:site` 20/20 — PASS.
- Sin verificar: build conectado a TinaCloud y login real.

## Implementación cerrada

- La FAQ Pasco conserva cuatro preguntas nativas y su fuente schema 4:4.
- El encabezado sigue ocupando cuatro columnas desktop, pero su H2 ya no escala
  hasta `7rem`: queda entre `4rem` y `4.5rem`, limitado por su propio rail.
- `PASCO QUESTIONS` termina antes del divisor y de la columna de preguntas.
- No cambiaron copy, HTML, orden DOM, colores, fotografías, schema, estado
  `ready/index`, sitemap ni `llms.txt`.

## QA ejecutada

- `npm run validate:tina` — PASS: 5 colecciones, 38 documentos, 20 rutas y 19
  contratos de renderer.
- `npx astro build` — PASS: 20 rutas prerenderizadas.
- `npm run install:netlify-headers` + `npm run validate:site` — PASS 20/20 en
  staging.
- Playwright — PASS en 1728, 1440, 1200, 900 y 390 px: cero overflow; el título
  permanece dentro del header y separado de la lista en layouts de columnas.
- Interacción — PASS: cuatro `<details>`, segunda pregunta abre; consola 0/0.
- Impeccable detector layout/final — `[]`; `git diff --check` — PASS.
- `npm run build:local` llegó hasta Tina y no pudo abrir `::1:4001` por el
  sandbox. Las fases verificables se ejecutaron por separado sin errores.

## Pendientes operativos

- Hacer push y confirmar el deploy; el agente tiene prohibido hacer push.
- En producción, confirmar que las 18 URLs indexables no reciben noindex HTTP y
  solicitar indexación en GSC donde corresponda.
- Verificar TinaCloud autenticado y Realtime de GA4/Clarity en producción.
- Privacy conserva `draft/noindex`; Thank-you y 404 permanecen noindex por
  diseño.

## Operación Git

- Commit funcional local: `f9865ba`.
- El cierre documental se registra en un segundo commit local.
- No ejecutar `./scripts/handoff.sh` porque incluye push.
- No preparar `.handoff/sessions/*.jsonl` para commit.
