# Xalafest: objetivo y alcance

## Contexto
Xalafest es una expo venta con expositores de emprendimientos. La asignación de mesas se muestra en un croquis interactivo.

## Objetivo
Contar con una app en línea para administrar ediciones, mesas, expositores y pagos, y mostrar la disponibilidad en tiempo real.

## Usuarios
| Usuario | Puede ver | Puede editar |
|---|---|---|
| Administrador general y editores (inician sesión con correo y contraseña) | Croquis, expositores, emprendimientos, pagos, hoja de cálculo y usuarios | Sí, según `03-usuarios-y-permisos.md` |
| Lector (inicia sesión con correo y contraseña) | Croquis, reservas (con sus pagos) y hoja de cálculo | No (solo lectura) |
| Público (sin inicio de sesión) | Home, ediciones, croquis, ubicación, número y disponibilidad de las mesas, comentarios de zonas marcados como públicos, programa artístico y patrocinios | No |

- Habrá 3 organizadores al inicio. Pueden agregarse más.
- El público no debe recibir datos de expositores ni de pagos.
- Los expositores no solicitan mesa desde la app ni desde el sitio en esta versión. Un organizador registra la reserva.

## Estructura del sitio
- **Home:** título, carrusel grande con fotos y carteles de ediciones pasadas, lista de ediciones publicadas y enlace a patrocinios. Diseño simple, sin fondo naranja ni triángulos decorativos.
- **Edición:** programa artístico (carrusel de carteles), resumen del evento, croquis interactivo, mapa de ubicación y, al final, la invitación a patrocinar.
- **Patrocinios:** información para interesados, carrusel horizontal continuo con logo y nombre de las empresas que han apoyado, y datos de contacto.
- **Panel del organizador:** croquis, reservas (con búsqueda y filtros), hoja de cálculo, usuarios y ajustes. Los pagos se consultan y registran dentro de cada reserva.

## Primera versión
- Ediciones: el administrador general o un editor crea, edita y publica ediciones. Cada una tiene su croquis, precios, fechas, carteles y ubicación.
- Distribución de 35 mesas para la edición Día de Reyes (edición de ejemplo).
- Croquis interactivo, adaptado a celular, con elementos y zonas editables (mover, cambiar tamaño, girar, copiar, pegar y eliminar).
- Disponibilidad en tiempo real.
- Registro de expositor y emprendimiento por mesa. Un expositor puede reservar varias mesas y su información se reutiliza sin capturarla de nuevo.
- Media mesa o mesa completa, por 1 o 2 días. No se distingue lado A o B.
- Descuentos por reserva.
- Registro de pagos y devoluciones dentro de cada reserva, y cálculo del faltante. Toda reserva se registra con un anticipo.
- Lo que se elimina se guarda en Archivados y puede restaurarse.
- Lista de reservas con búsqueda y filtros.
- Copia automática de la información a una hoja de cálculo en línea (una hoja por edición, una fila por mesa reservada), actualizada con cada cambio, con resumen de total recaudado y pendiente.
- La hoja de cálculo y los datos privados solo son accesibles para organizadores.
- Idioma: español.

## Posteriormente
- Subir un croquis dibujado y convertirlo con IA en un croquis editable (por evaluar).
- Posible versión SaaS para otros organizadores de eventos (por evaluar).

## Fechas
Las fechas son de ejemplo: sábado 9 y domingo 10 de enero de 2027 (sede de ejemplo: explanada de Xallitic, Xalapa). Las fechas reales se configuran por edición.

## Decisiones tomadas
- Parcial: se muestra al público en naranja con ícono de mitad. Ocupada: solo color rojo, sin ícono.
- Las mesas no tienen lado A ni B.
- Los 7 días naturales previos se cuentan desde la fecha del evento (primer día).
- Toda reserva se registra con un anticipo mayor a cero; no existen reservas sin pago.
- Los pagos se registran dentro de cada reserva. No hay sección de Pagos aparte.
- La hoja de cálculo tiene una pestaña por edición, una fila por mesa reservada y no incluye observaciones, fechas ni referencias de pago, ni registros archivados. Las reservas canceladas permanecen con estado «Cancelada».
- Solo el administrador general da de alta usuarios y asigna la contraseña inicial. El correo electrónico es el usuario.
- El rol Lector es de solo lectura y ve lo mismo que el editor.
- Los datos de fecha y referencia de pago se guardan o se reservan en la base de datos, pero no se muestran ni se capturan por ahora.

## Pendiente de definir
- Fechas y sede reales de cada edición.
- Si el croquis permitirá acercar y desplazar en celular (el prototipo lo muestra completo, sin desplazamiento).
- Hosting, dominio y cuenta de Google propietaria de la hoja de cálculo.
- Textos reales: descripción del evento, programa, niveles y montos de patrocinio, contacto y redes sociales.
- Aviso de privacidad, términos para expositores y autorización para usar fotos de personas.
- Cuántos organizadores serán administradores y cuántos editores, y si un editor puede editar el croquis (ver `03-usuarios-y-permisos.md`).
