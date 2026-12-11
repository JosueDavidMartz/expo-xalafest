# Xalafest: datos

## Campos
| Grupo | Campo | Obligatorio |
|---|---|---|
| Expositor (reutilizable) | Nombre | Sí |
| Expositor (reutilizable) | Teléfono | Sí |
| Emprendimiento (reutilizable) | Nombre | Sí |
| Emprendimiento (reutilizable) | Giro o productos | Sí |
| Emprendimiento (reutilizable) | Redes sociales | No |
| Reserva | Edición del evento | Sí (automático) |
| Reserva | Número de mesa | Sí |
| Reserva | Modalidad | Sí |
| Reserva | Día(s) | Sí |
| Reserva | Precio de lista | Sí (según la edición) |
| Reserva | Descuento | No (por omisión, $0) |
| Reserva | Precio total | Sí (automático: lista − descuento) |
| Reserva | Observaciones | No |
| Reserva | Registrada por (organizador) | Sí (automático) |
| Reserva | Última modificación | Sí (automático) |
| Reserva | Cancelada (sí o no) | Sí (automático, por omisión no) |
| Reserva | Archivada (quién y cuándo) | Solo si se archiva (automático) |
| Pago | Tipo (pago o devolución) | Sí |
| Pago | Fecha | Sí (automática: fecha de registro; no se muestra por ahora) |
| Pago | Monto | Sí |
| Pago | Referencia de transferencia | No se captura por ahora (campo reservado para el futuro) |
| Pago | Registrado por | Sí (automático) |
| Pago | Archivado (quién y cuándo) | Solo si se archiva (automático) |
| Edición | Nombre, sede, fechas, precios, resumen y carteles | Sí (nombre, sede y fechas) |
| Edición | Dirección para el mapa de ubicación | Sí |
| Croquis (por edición) | Mesas: número, posición | Sí |
| Croquis (por edición) | Elementos: tipo (baño, escaleras, árbol, maceta, contacto eléctrico), posición y tamaño | No |
| Croquis (por edición) | Zonas: posición, tamaño, color de la línea punteada, comentario y si el comentario se muestra al público | No |
| Edición | Publicada (sí o no) | Sí |
| Patrocinador | Nombre y logo | Nombre sí, logo no |
| Usuario | Nombre, correo electrónico (usuario, único), rol (administrador general, editor o lector) y activo | Sí |

## Datos calculados
- Total pagado = pagos − devoluciones (sin contar registros archivados).
- Faltante = precio total − total pagado.
- Estado de la reserva: apartada, liquidada, atrasada o cancelada.
- Estado de la mesa por día: disponible, parcial u ocupada.

## Hoja de cálculo
Cada edición tiene su propia hoja (pestaña), con el nombre de la edición (por ejemplo, «Día de Reyes»). La hoja tiene una sola tabla, con **una fila por mesa reservada**, y se actualiza con cada cambio. La actualiza la app. Los cambios se hacen en la app, no en la hoja.

Si un expositor reserva dos mesas, se insertan dos filas separadas. Los datos del expositor se repiten y solo cambia el ID.

**Columnas:** ID, responsable (nombre), emprendimiento, giro, mesa, modalidad, día(s), precio de lista, descuento, total pagado, faltante, estado, teléfono, redes sociales, registrado por y última modificación.

**Estado en la hoja:** Pagado, Apartado (con saldo) o Cancelada.

**Resumen** (en otra zona de la misma hoja): total recaudado, total pendiente, total por cobrar (lista menos descuentos), mesas registradas y expositores registrados. Se calculan con las mesas registradas en esa edición.

**Lo que la hoja no incluye por ahora:**
- Observaciones.
- Fecha y referencia de los pagos.
- Registros archivados ni quién los archivó. Al archivar una reserva, su fila sale de la hoja. Al restaurarla, vuelve a aparecer.

La app sí conserva observaciones, fecha y referencia de los pagos y los archivados. El diseño de la hoja debe permitir agregar después las columnas de observaciones, fecha del pago y referencia del pago sin reorganizar el resto. Con varios pagos por mesa, esas columnas requerirán una tabla de pagos aparte o una columna con el último pago. Eso se decide cuando se agreguen.

**Reservas canceladas:** permanecen en la hoja con el estado «Cancelada». Su faltante es $0, no cuentan en el total por cobrar ni en mesas o expositores registrados, y su total pagado refleja la devolución.

**Pagos:** se registran dentro de cada reserva (mesa). Cuando se agreguen a la hoja las columnas de fecha y referencia de pago, cada fila mostrará la fecha y la referencia del último pago de esa reserva, y el total pagado acumulado de todos sus pagos.

## Privacidad
El público solo recibe número, ubicación y disponibilidad de las mesas, los elementos del croquis y los comentarios de zona marcados como públicos. No recibe datos de expositores ni de pagos.
