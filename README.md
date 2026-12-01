# HaNet · landing

La página del proyecto [HaNet](https://github.com/HaNet-Chile/hanetcl), para `hanet.muxp.art`. Hecha con [Astro](https://astro.build): una sola página estática, sin backend ni cookies.

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # sitio estático en dist/
```

- Textos: `src/data/content.ts` (vista para instituciones y vista para estudiantes, `#estudiantes`).
- Página: `src/pages/index.astro`; estilos en `src/styles/landing.css`; interacción en `src/scripts/landing.ts`.
- Capturas del teléfono: `public/screens/` (la app web con datos de ejemplo, sin personas reales).
- Novedades: `npm run build` trae las últimas versiones de `constants/changelog.json` de hanetcl (`scripts/sync-changelog.mjs`); sin red, usa la copia de `src/data/changelog.json`.

Se publica en Cloudflare: cada push a `main` lo construye (`npm run build`, carpeta `dist`).

Este repositorio es público: nunca subas secretos ni datos de estudiantes. La fuente Google Sans Flex va con su licencia (`src/assets/fonts/OFL.txt`).

## Licencia

El código de HaNet es **source-available** bajo la [Business Source License 1.1](LICENSE). Puedes leerlo, copiarlo, modificarlo y usarlo (también en producción, por ejemplo dentro de tu institución), pero no ofrecerlo a terceros como un servicio que compita con HaNet. Cuatro años después de publicada cada versión pasa a AGPL v3. No es una licencia open source "oficial" (OSI) mientras tanto.

La licencia no cubre el nombre ni el logo de HaNet. Las fuentes y otras dependencias mantienen sus propias licencias.
