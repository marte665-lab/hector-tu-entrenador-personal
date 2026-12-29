# Cómo está hecha la app (notas técnicas)

Actualizado: 29 dic 2026 (última versión subida: commit 90ed716, `sw.js` cache v18).

## Archivos
- `index.html` — toda la app (~3.200 líneas, ~273 KB): HTML + CSS + JS en un solo archivo.
- `sw.js` — service worker (sin conexión). Constante `CACHE`.
- `manifest.webmanifest` e `icons/` — instalación como PWA (colores laca y ónix).
- `supabase/esquema.sql` — tablas, políticas y funciones de la base. Migraciones nuevas irán en `supabase/migraciones/`.
- `.nojekyll` — GitHub Pages sirve los archivos tal cual.

## Datos
- Todo se guarda en `localStorage`: `db` (datos), `hector-gym-tema` (tema del administrador), `hector-gym-sesion` (sesión).
- Nube: Supabase propio y gratis de Héctor. El objeto `NUBE = {url, key}` está en `index.html`; si va vacío, la app funciona en modo local.
- El administrador sincroniza con `sincronizarAdmin`. Los clientes **solo leen**, con la función `cliente_datos` (RPC).
- Navegación por hash (`#/ruta`) con la función `route()`.

## Portal del cliente (modo "nx", diseño neón)
- Fondo negro, tarjetas con neón, menú inferior (`navPortal`), hoja de acciones (`abrirSheet` / `cerrarSheet`), avisos flotantes (`snack` = `avisoFlotante`), animaciones de ejercicios (motor `FG`).
- Temas de color en el mapa `NEON`: amarillo, verde, azul, rosado, morado y "Laca y Ónix" (`laca`).
- Login y portal usan siempre la paleta Ónix oscura (`PALETAS.onix.o`), no el tema del administrador.

## Administrador: motor de temas 60/30/10
- `PALETAS`: 7 paletas, cada una con variante oscura `o` y clara `c`: onix "Ónix y Laca", laca "Laca y Fucsia", marfil "Marfil y Turquesa", zafiro "Zafiro y Naranja", costa "Costa", bosque "Bosque", ambar "Ámbar Atardecer".
- Campos de cada variante: `pg, sf, sf2, ln, ptx, pmu, stx, smu, ac, acs, ok, bad, warn` (página, superficie, línea, textos, acento, estados).
- Estado del tema `T0 = {paleta:'onix', modo:'oscuro', fuente:'m', letra:'m', negocio, nombre:'Héctor', v:3}`. Migración: si `saved.v !== 3` y no hay modo válido → laca y marfil quedan claros, el resto oscuro.
- `aplicarTema()` pone variables CSS (`--bg --card --card2 --line --tabbg --text --muted --stx --smu --y --y2 --yr --on --ys --ya --ok --bad --warn --fd`) y clases en `body`: `adm`, `sf-claro`, `pg-claro`, `f-g`, `f-i`.
- Interruptor luna/sol: `modoSwitch()` y `alternarModo()`, en el encabezado `.adm-acc`.
- Pantalla "Editar app" (`vistaPersonalizar`): modo, 7 paletas, estilo de letra, tamaño de letra, nombres.
- Estilos de letra (`FUENTES`): Moderna (la del sistema), "Estilo Gastie" → Playfair Display, "Estilo Gimolla" → Cormorant Garamond (Google Fonts, cargadas al elegirlas con `cargarFuente`). Gastie y Gimolla reales son de pago y no están disponibles.
- La política de seguridad (CSP) del `index.html` permite `fonts.googleapis.com` y `fonts.gstatic.com`.
- Seguridad: los nombres de clientes se escapan al mostrarlos (`esc()`, `ini()`); no mostrar texto del usuario sin escapar.

## Google Sheets (Asistencia)
- Ajustes guarda la URL de un Google Apps Script en `db.cat.sheetsUrl` (`guardarSheetsUrl`, debe empezar con https://).
- `enviarAGoogleSheets(c, accion, fechaDia, viaQR)` hace POST JSON (`mode:'no-cors'`, `text/plain`).
- Campos que envía: evento, metodo (QR/MANUAL), fecha_registro, fecha_asistencia, cliente_id, cliente_nombre, telefono, plan, inicio_ciclo, dias_ciclo, asistencias_ciclo, meta_asistencias, premio_10_listo (SI/NO), descuentos_canjeados.
- Eventos: asistencia_qr, asistencia_marcada, asistencia_quitada, activar_control, pausar_control, canje_10_porciento.
- No reintenta sin conexión y no muestra errores. Héctor recibió un Apps Script con `prepararHoja()` (títulos en español, formato, fila congelada) y debe reimplementarlo como "Nueva versión". Falta confirmar que le salió bien.

## Artefacto de Claude
- Existe una copia de la app como artefacto privado de Claude, titulada "Héctor Tu Entrenador Personal" (buscar con `list_artifacts`; no está compartido).
- Se arma desde el repositorio con un script del espacio de trabajo: quita CSP, manifest y service worker, deja `NUBE` vacío (modo local, sin claves), cambia `alert/confirm/prompt` por avisos dentro de la página, guarda archivos con la capacidad `downloads`, y carga datos de demostración una vez.
- Capacidades declaradas: `downloads` y `camera`. Se vuelve a publicar con `publish_files` (primero `list_files`, luego `base_version` = última versión).
- Decir siempre "creé/actualicé el artefacto", nunca "publiqué" (no está compartido).

## Pruebas (Playwright + Chromium, sin red)
Los scripts viven en el espacio de trabajo temporal de Claude y se pierden entre sesiones; si no están, recrearlos con estas ideas:
- Servir la carpeta con `python3 -m http.server` y simular Supabase con `page.route`.
- Auditoría de contraste en las 14 variantes (7 paletas × oscuro/claro) y 14 pantallas del administrador: cero grupos con contraste bajo.
- Portal del cliente: `body.nx` activo, barra `nxbar`, sin errores en consola.
- Administrador: crear/editar cliente, pagos, horarios, escáner QR, planes.
- Tema: migración de versiones, interruptor de modo que persiste al recargar, cambio de paleta y de letra.
- QR de asistencia: el QR lleva un enlace (abre desde la cámara del celular).
- Nota: Google Fonts da 403 en el sandbox; no se puede ver cómo se ven las letras serif ahí.

## Cosas que no se han podido verificar
Cómo se ven Playfair/Cormorant en el celular de Héctor, el despliegue real en GitHub Pages (no se puede leer desde el sandbox), el Samsung Note 10 real y el Apps Script contra Google.
