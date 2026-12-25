# Log técnico de la nube

| Fecha | Sesión | Qué pasó |
|---|---|---|

- 2026-11-30 tarde EU: WebFetch a facebook.com falla con ENOTFOUND (host fuera de la red permitida); el push desde la rama local main-9m9nlx necesita `git push origin HEAD:main`; rebase de «en curso» chocó en cola.md con otras sesiones (resuelto conservando ambas líneas).

- 2026-12-02 mañana EN: el push con `git push origin main` falla (non-fast-forward) desde la rama local main-yg3jvh; funciona `git push origin HEAD:main`.

- 2026-12-04 tarde ES: un conteo `ads_library_search` con `countries: ["AR"]` + page_id devolvió error de la API (reintento pendiente); la API no trae el cuerpo del copy ni URL, así que el embudo WA no se puede leer.
- 2026-12-15 tarde BR: conflicto de git en `cazas/cola.md` al pushear la línea «en curso» (otra rutina escribió la bitácora); resuelto conservando ambas líneas.

- 2026-12-15 ES tarde: WebFetch a www.facebook.com no resuelve (ENOTFOUND, host fuera del network permitido); API sin fallas.
- 2026-12-25 ES: el push a main no se hizo: el entorno limita a la rama main-ehawih; el trabajo queda en origin/main-ehawih.
