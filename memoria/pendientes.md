# Historial corto y pendientes

Actualizado: 29 dic 2026.

## Lo que ya se hizo (diciembre 2026)
- **Parte 1 — QR de asistencia:** el QR ahora lleva un enlace y abre desde la cámara del Samsung Note 10. Los QR impresos viejos hay que volver a descargarlos.
- **Parte 2 — diseño neón del cliente:** fondo negro, 5 temas + "Laca y Ónix", menú inferior, hoja de acciones, animaciones de ejercicios.
- **Administrador reorganizado:** cada botón muestra información propia, sin mostaza ni dorado, paletas 60/30/10 (commit 3edca32).
- **Revisión:** las iniciales de clientes se escapan para que un nombre con símbolos no rompa la lista (commit 1ced32b, cache v17).
- **Temas nuevos del administrador:** Costa, Bosque y Ámbar Atardecer, interruptor de modo oscuro/claro con luna y sol, estilos de letra Gastie/Gimolla (commit 90ed716, cache v18).
- **Artefacto de Claude** de la app creado y actualizado.
- **Google Sheets (Asistencia):** explicado para qué sirve; se entregó un Apps Script mejorado con títulos.

## Pendiente
1. **Parte 3** (esperando que Héctor confirme):
   - Referidos: código personal `PREF-XXXX` y enlace de invitación / campo en el registro.
   - Pantallas de administración de rutinas, dietas y mensajes (mensajes por día `db.cat.mensajesDia` y mensaje personal `c.mensaje`).
   - Avisos flotantes con "Deshacer" en lugar de ~16 `alert()` y 19 `confirm()`.
   - Jalar para actualizar (llama a `sincronizarAdmin`).
   - Deslizar en la lista de clientes: un lado = asistencia/WhatsApp, el otro = registrar pago.
   - Migración SQL `supabase/migraciones/…referidos.sql` (+ `supabase/esquema.sql` + README). **Solo como archivo; no aplicarla a su base sin su permiso explícito.**
2. **Revisión de seguridad** del código y del SQL (sin acceso a la base real sin permiso). Héctor aún no eligió entre esto y la Parte 3.
3. Confirmar con Héctor que la hoja de Google Sheets ya muestra títulos y formato.
4. Ofrecido y sin pedir: volver a poner el control de acento/brillo por día en el administrador; agregar el dorado `#E9C46A` a Costa (él pidió quitar dorado, por eso no está); hacer el artefacto una app que guarde datos de verdad; ajustar las letras serif si no le gustan en su celular.
