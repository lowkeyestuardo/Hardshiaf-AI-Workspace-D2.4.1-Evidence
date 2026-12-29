# HARDSHIAF D2.4.1 - Evidencia pública

**Estado:** `HARDSHIAF D2.4.1 — FULL QA — STABILITY — RECOVERY — CONTROLLED DISK CLEANUP — PORTABLE VERIFIED.`

`PRODUCTION CHANGES NOT AUTHORIZED.`

Este repositorio contiene **solo evidencia medida y recursos de marca** de la entrega local HARDSHIAF D2.4.1, ejecutada sobre **D2.4.0 congelado** (sin modificar D2.4.0, entregas anteriores, bot de producción, `.env`, configuración/credenciales/sesiones de OpenCode, proyectos personales ni el perfil real). Todo el desarrollo, las pruebas y la limpieza se hicieron en `D2_4_1_DEVELOPMENT` con perfiles QA aislados (`HARDSHIAF_WORKSPACE_HOME`).

## Contenido

| Carpeta | Contenido | Cantidad |
|---|---|---:|
| `evidence/` | Evidencia medida: auditoría de disco JSON, rendimiento, protección D2.4.0, verificaciones reales de OpenCode y GUI, manifiesto/verificación portable, backup, lista y resultado de limpieza, log de borrado, logs de pruebas post-limpieza | 21 archivos |
| `resources/` | Recursos de marca HARDSHIAF (icono, logo, emblema, wordmark, splash, logo original) | 7 archivos |

No se publica `.env`, tokens, contraseñas, claves privadas, bases de datos reales, `settings.json` real, backups, perfiles QA ni `Hardshiaf.exe`. El escaneo de secretos y la comprobación directa de que la contraseña/token Basic de OpenCode no aparecen en el material publicado están en `evidence/D2_4_1_PREPUBLICATION_VERIFICATION.json` (Gist).

## Código, documentación y manifiesto

El código fuente completo de la app y de la copia aislada del bot, los 7 informes D2.4.1, las 45 pruebas nuevas y las 69 heredadas, las herramientas de verificación, el manifiesto SHA-256 (`D2_4_1_SHA256_MANIFEST.txt`), el índice de publicación y la recuperación exacta de bytes están en el **Gist secreto** de la entrega:

- <https://gist.github.com/lowkeyestuardo/ad9b760361ad14cc5591a40025a5d249>

El Gist incluye `D2_4_1_GIST_PUBLICATION_INDEX.txt` (mapa nombre plano → ruta original), `D2_4_1_GIST_EXACT_BYTES_RECOVERY.json` (recuperación exacta base64 de los 52 archivos CRLF normalizados a LF por GitHub) y los auxiliares de verificación de publicación.

## Resumen de resultados medidos

- **121 pruebas automatizadas pasan, 0 fallan** tras la limpieza: 69 suite principal heredada (242.02 s) + 45 pruebas nuevas D2.4.1 (400.91 s) + 7 lado bot (0.89 s). Reproducible desde el Gist.
- **OpenCode real v2.6.2 (API): 32/32 checks** `true`, `errors: []`: autenticación, sesión real, modelo, streaming, herramienta `write`, archivo `saludo_d241.txt` = `HOLA_D241`, continuación, permisos reales rechazar/conceder, interrupción, recuperación con cliente nuevo, Mind con evidencia en disco, deduplicación e inyección de contexto. Sesiones temporales eliminadas (25 → 27 → 25).
- **GUI real contra OpenCode real: 15/15 checks** `true`: dos sesiones/pestañas reales aisladas, modelo persistido, tarjetas de permiso reales (rechazo y `once`), reinicio con restauración de pestañas y contexto. `opencode.json`/`service.json` sin cambios.
- **Distribución portable D2.4.1 independiente**: 131 archivos, 58,024,899 B en `portable_dist/Hardshiaf/`; `Hardshiaf.exe` 56,107,092 B SHA-256 `d6a061a663c0db77182f1c023fedeca681cd9d5c983b0e2885e120b01c07e842`; ZIP 57,614,659 B SHA-256 `dc56469714926e31a3928580710c33add3c6c4667918add485b34e8170445335`. Verificación externa 10/10 pasos y apertura real con acceso directo nuevo.
- **Limpieza controlada de disco** (auditoría de solo lectura previa): 10 grupos, **526 archivos**, **301.61 MiB** según registro por archivo y 62 directorios; workspace 4,902,010,226 B → 4,644,824,694 B (**245.27 MiB** recuperados) y temporales propios `d241_*` 58,850,900 B (**56.12 MiB**); ahorro neto medido **316,036,432 B (301.40 MiB / 0.2943 GB)**. Nada movido ni reconstruido; `.venv` D2.4.0 conservado. 796/796 archivos D2.4.0 intactos tras cada grupo.
- **Verificación posterior a la limpieza: 12/12 checks** `true`: D2.4.0 (796 archivos, 234 filas de manifiesto, portable, ZIP, acceso directo), portable D2.4.1, ejecución `--diagnose`/smoke/restauración, dependencias (`pip check` OK) e imports. Perfil real sin cambios durante limpieza y verificaciones.
- **Rendimiento vs D2.4.0**: frío 1329.7 ms vs 1184.6 ms (+12.2 %); caliente 1265.9 ms vs 1151.2 ms (+10.0 %); RSS reposo 127.1 MB vs 128.4 MB (−1.0 %); CPU reposo 0.2 % vs 0.0 %; navegación 1.ª pasada mediana 201.5 ms vs 128.8 ms y 2.ª pasada 161.0 ms vs 143.0 ms. Regresiones y varianza de entorno explicadas en `D2_4_1_STRESS_TEST_REPORT.md`.

## Desviación declarada y limitaciones

- **Perfil real:** `mind.sqlite3` y `settings.json` reales tienen hashes distintos del baseline `protected_before_d241.json` (mismo tamaño: 172,032 B y 3,471 B; mtime 2026-12-29 14:51:06 local, antes de iniciar D2.4.1 y de la limpieza). Contenido auditado sin datos QA ni secretos; causa probable: ejecución manual de `main.py --smoke-out` sin `HARDSHIAF_WORKSPACE_HOME` aislado durante la depuración. La limpieza y las verificaciones posteriores no lo modificaron. Se documenta en `D2_4_1_INTEGRITY_REPORT.md` y `D2_4_1_REMAINING_ISSUES.md`.
- **Bloqueado:** Discord real y moderación (sin token de bot de desarrollo ni servidor privado; auditado solo con mocks, sin usar el `.env` de producción); SSH/VPS real (sin credenciales; sigue deshabilitado); subida de `.exe`/ZIP como Release de GitHub (límite de 5 MiB del navegador, sin `gh`/token).
- **Simulado y declarado:** DPI 125 %/150 % con `QT_SCALE_FACTOR` en procesos aislados (no cambio de DPI físico); cierre inesperado con `os._exit` en subproceso + reapertura (no reinicio físico de Windows); reinicio de servicio OpenCode simulado en el cliente.
- **Heredado:** diff/revert de OpenCode sin git devuelve diff vacío; `--diagnose`/smoke informan `build: D2.4.0` y versión `0.4.0` (etiqueta inmutable conservada); etiqueta de backup `HARDSHIAF D2.3.1`. Detalle completo en `D2_4_1_REMAINING_ISSUES.md`.

## Verificación

- Manifiesto SHA-256 de la entrega: `D2_4_1_SHA256_MANIFEST.txt` (159 entradas: 131 texto en el Gist + 28 activos en este repositorio, más el alias del manifiesto).
- Los 28 activos de `evidence/` y `resources/` se publican byte a byte contra el staging congelado; sus SHA-256 están en el manifiesto y en la verificación de publicación del Gist.
- Recuperación local del `.exe`: `D2_4_1_DEVELOPMENT/portable_dist/Hardshiaf/Hardshiaf.exe` (no publicado por tamaño) y `Hardshiaf_D2.4.1_portable.zip`; reconstruible desde el código del Gist con `BUILD_PORTABLE.bat`.

## Recursos

- Evidencia: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.4.1-Evidence/tree/main/evidence>
- Recursos: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.4.1-Evidence/tree/main/resources>
- Gist secreto: <https://gist.github.com/lowkeyestuardo/ad9b760361ad14cc5591a40025a5d249>

`HARDSHIAF D2.4.1 — FULL QA — STABILITY — RECOVERY — CONTROLLED DISK CLEANUP — PORTABLE VERIFIED.`

`PRODUCTION CHANGES NOT AUTHORIZED.`
