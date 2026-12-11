# Xalafest: usuarios y permisos

Habrá 3 organizadores al inicio, cada uno con su propia cuenta. Pueden agregarse más.

| Acción | Administrador general | Editor | Lector | Público |
|---|---|---|---|---|
| Ver croquis, numeración y disponibilidad en tiempo real | Sí | Sí | Sí | Sí |
| Ver comentarios de zonas del croquis | Sí (todos) | Sí (todos) | Sí (todos) | Solo los marcados como públicos |
| Ver datos de expositores | Sí | Sí | Sí | No |
| Registrar y editar expositores y emprendimientos | Sí | Sí | No | No |
| Ver pagos y faltantes (dentro de cada reserva) | Sí | Sí | Sí | No |
| Buscar y filtrar reservas | Sí | Sí | Sí | No |
| Ver la hoja de cálculo | Sí | Sí | Sí | No |
| Registrar y modificar pagos y devoluciones | Sí | Sí | No | No |
| Aplicar descuentos | Sí | Sí | No | No |
| Cancelar reservas y liberar mesas | Sí | Sí | No | No |
| Eliminar registros (se envían a Archivados) y restaurarlos | Sí | Sí | No | No |
| Ver registros archivados | Sí | Sí | Sí | No |
| Crear, editar y publicar ediciones; configurar precios | Sí | Sí | No | No |
| Agregar, eliminar, mover y cambiar el número de mesas | Sí | No | No | No |
| Agregar, mover, girar, copiar, pegar, eliminar y cambiar el tamaño de elementos y zonas del croquis; editar el comentario de las zonas | Sí | No | No | No |
| Administrar logos de patrocinadores y carteles | Sí | Sí | No | No |
| Registrar usuarios (de cualquier rol) y asignar roles | Sí | No | No | No |
| Dar de baja usuarios | Sí | No | No | No |
| Ver la lista de usuarios | Sí | Sí | No | No |

## Reglas de acceso
- Administrador, editores y lectores inician sesión con correo electrónico y contraseña. El correo es el usuario y no se repite. El público no necesita cuenta.
- El rol Lector es de solo lectura: no puede crear, editar, archivar ni eliminar nada, y no ve Usuarios ni Ajustes.
- Solo el administrador general da de alta usuarios de cualquier rol y asigna la contraseña inicial. También puede cambiar el rol de un usuario y darlo de baja.
- El lector ve lo mismo que el editor (incluidos montos de pagos y datos de los expositores), sin poder modificar nada.
- Los permisos se validan en la base de datos, no solo en la pantalla.
- Siempre debe existir al menos un administrador general activo.
- Cada cambio guarda quién lo hizo y cuándo.
- Los expositores no tienen cuenta ni solicitan mesa desde la app en esta versión.

## Pendiente de definir
- Cuántos organizadores serán administradores y cuántos editores.
- Si el croquis (elementos y zonas) también debe poder editarlo un editor.
