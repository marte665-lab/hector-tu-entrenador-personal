# Héctor Tu Entrenador Personal — memoria activa

Léeme primero. Aquí está lo que hay que saber para seguir trabajando en esta app sin empezar de cero.
El detalle está en la carpeta `memoria/`:

- `memoria/app.md` — cómo está hecha la app (archivos, datos, temas, Google Sheets, artefacto, pruebas).
- `memoria/pendientes.md` — historial corto de lo hecho y lo que falta.

## Quién y qué
- Dueño: Héctor, entrenador personal independiente en Definition GYM (Santiago de los Caballeros, RD).
- Usa un celular Android (Samsung Note 10). Escribe en español y hay que responderle en español, con palabras sencillas.
- App: un solo `index.html` (PWA) en GitHub Pages: https://marte665-lab.github.io/hector-tu-entrenador-personal/
- Repositorio: marte665-lab/hector-tu-entrenador-personal. La rama de trabajo `nueva-version` y `main` van iguales.

## Reglas de trabajo (las que Héctor ha ido pidiendo)
1. **No tocar su base de datos real de Supabase sin que él diga que sí.** Los cambios de base de datos se preparan solo como archivo en `supabase/` y se le explican.
2. Cada cambio en `index.html` que el cliente deba recibir → subir el número de `CACHE` en `sw.js` (ahora `hector-entrenador-v18`).
3. Probar antes de subir (ver `memoria/app.md`, sección Pruebas). Contraste de colores sin grupos bajos en todas las paletas.
4. Subir a `main` con `git fetch` y avance rápido (`--ff-only`). Nunca `--force`.
5. No saltarse bloqueos de red ni de sitios (TikTok, GitHub por scraping, etc.): decirle claramente que no se pudo y pedirle que cuente o mande capturas.
6. En el panel de administrador **no usar colores mostaza ni dorado**; el amarillo es "amarillo laca" con "negro ónix". Regla 60/30/10 (60% base, 30% secundario, 10% acento).
7. Nunca guardar claves, contraseñas ni datos de clientes en este repositorio (es público).
8. Al terminar: dos frases con lo que salió, y una siguiente acción posible.

## Cómo se conecta con la memoria de Claude
Lo que Héctor ha dicho y decidido vive en la memoria de Claude (archivo `app-gimnasio`, enlazado con `definition-gym`).
Lo técnico vive aquí. Si cambias algo importante, actualiza `memoria/` en el mismo commit.
