# Expo XalaFest: requisitos técnicos

## Plataforma
- App web adaptada a celular y computadora.
- Hosting: Vercel, Netlify o Cloudflare Pages (por elegir).
- Base de datos, inicio de sesión y tiempo real: Supabase.
- Código en GitHub.
- Archivos (carteles y logos de patrocinadores): almacenamiento de Supabase.

## Inicio de sesión
- Administrador, editores y lectores inician sesión con correo electrónico y contraseña.
- Las contraseñas las maneja el servicio de autenticación. Nunca se guardan en el código.
- El público no necesita cuenta.
- El correo es el usuario y es único. El administrador general da de alta a cada usuario y asigna su contraseña inicial.

## Croquis
- Referencia: `Croquis_expositores_xallitic_2026.png` (35 mesas, 4 carpas).
- Distribución de la edición Día de Reyes (Xallitic Reyes 2026), explanada de Xallitic, Xalapa.
- Espacio público y abierto con varias entradas; las escaleras se señalan como entradas principales.
- Al iniciar, las 35 mesas están disponibles. Ignorar los colores rojos de la imagen.
- Dibujado como gráfico interactivo (SVG), no como imagen fija.
- Mesas, elementos y zonas guardados como datos (posición, tamaño y número), por edición.
- Cada edición tiene su propio croquis y sus precios. Al crear una edición se puede copiar el croquis de otra o empezar en blanco.
- Elementos: baño, escaleras, árbol, maceta y contacto eléctrico. Zonas: área cubierta con línea punteada y un comentario (por ejemplo, zona de comida o de espectáculo).
- Los comentarios de zona son opcionalmente públicos. Los organizadores siempre los ven.
- Editor del croquis (solo administrador general):
  - Un ícono pequeño en una esquina activa y desactiva la edición.
  - Con la edición activa, las mesas y los elementos se arrastran y un desplegable agrega elementos al croquis.
  - Los controles aparecen sobre el elemento seleccionado, sin paneles aparte: arrastrar el elemento lo mueve, el punto azul de la esquina inferior cambia el tamaño, el control circular de arriba lo gira con rotación libre y una × roja, ligeramente separada de la esquina, lo elimina.
  - Atajos estándar de teclado (copiar, cortar, pegar, duplicar, eliminar y mover con flechas). No se muestran en la pantalla. Un elemento copiado se puede pegar en otra edición.
  - El comentario de una zona se edita en un cuadro flotante junto a la zona, con color y opción de mostrarlo al público, y se actualiza en el croquis mientras se escribe.
  - Las mesas conservan numeración única. Repetir un número requiere confirmación.
- Al reservar, el organizador puede elegir un expositor guardado para reutilizar sus datos.
- Pendiente: si el croquis permitirá acercar y desplazar en celular (el prototipo lo muestra completo, sin desplazamiento).

## Ubicación
- Cada edición muestra un mapa de ubicación (Google Maps) debajo del croquis, con una dirección configurable.

## Seguridad
- Permisos según `03-usuarios-y-permisos.md`, validados en la base de datos.
- El público consulta solo número, posición y disponibilidad de las mesas, elementos del croquis y comentarios públicos.
- Las claves privadas nunca van en el código del navegador.
- La base de datos impide reservas traslapadas.
- Eliminar es archivar (borrado lógico), con quién y cuándo. Restaurar no puede generar traslapes.
- Cada cambio guarda quién lo hizo y cuándo.

## Formulario de reserva (sobre el croquis)
- Se abre con doble clic sobre la mesa. El título es el número de mesa y, si ya hay reserva, el nombre del emprendimiento.
- La ✕ de cierre está en la esquina. Si hay datos sin guardar, pregunta antes de cerrar.
- Reserva nueva: modalidad (solo las disponibles en esa mesa) y, únicamente si es mesa completa por 1 día, el día. Después, datos del expositor (con opción de reutilizar uno guardado), descuento, anticipo obligatorio y observaciones.
- Reserva existente: datos editables, resumen breve de una línea (por ejemplo, «Completa primer día, restan $750» o «Media ambos días, pagada») y un campo para registrar un pago.
- Un solo botón Guardar, al final, guarda todo el formulario (datos, pago y número de mesa).
- Un botón + verde y pequeño agrega otra reserva en la misma mesa; solo aparece si hay lugar.
- No se muestran fechas de pago ni se captura referencia (se guardan solo en la base de datos).

## Reservas
- Una tarjeta compacta por reserva: número de mesa, emprendimiento, modalidad, expositor y estado (Pagada, Resta $X o Cancelada). Al abrirla muestra el detalle, los pagos y las acciones.
- Búsqueda por emprendimiento, expositor, giro, teléfono o mesa, y filtros con contador: Todas, Con saldo, Pagadas y Canceladas.
- No existe una sección separada de Pagos.

## Diseño adaptable
- Toda la app funciona en celular, tableta y computadora. En computadora las listas se muestran en columnas y el croquis conserva su proporción.

## Hoja de cálculo
- Google Sheets, actualizada automáticamente desde el servidor con cada cambio.
- Una hoja (pestaña) por edición, con el nombre de la edición. Una sola tabla con una fila por mesa reservada y una zona de resumen con total recaudado y total pendiente (ver `04-datos.md`).
- La estructura debe permitir agregar columnas después (observaciones, fecha y referencia de pagos).
- Si falla el envío, se reintenta sin perder el registro.

## Qué simula el prototipo (y se construye de verdad en Code)
| En el prototipo | En la versión real |
|---|---|
| Datos en memoria, que se pierden al recargar | Base de datos en Supabase |
| Cambio de rol con botones (Público, Lector, Editor, Administrador) | Inicio de sesión con correo y contraseña; permisos validados en la base de datos |
| Botones «Cargar ejemplo» y «Vaciar» | Solo para pruebas, no se publican |
| Pestaña «Hoja» de solo lectura | Sincronización con Google Sheets desde el servidor |
| Mapa de ubicación ilustrativo con enlace a Google Maps | Mapa de Google Maps con la dirección configurada |
| Disponibilidad calculada en el navegador | Tiempo real mediante Supabase |
| Carteles y logos cargados en el navegador | Almacenamiento de Supabase |
| Fotos de ejemplo de ediciones pasadas | Fotos reales con autorización para su uso |

## Mantenimiento y crecimiento
- El croquis es un módulo independiente, integrable en el sitio web (por ejemplo, `/mapa`).
- Documentar instalación, publicación y respaldos.
- Probar reglas de ocupación, descuentos, pagos, archivado y permisos antes de publicar cambios.
- Diseñar los datos para que cada organización y cada edición estén separadas (base para una posible versión SaaS).

## Apariencia y tema
- Dos temas (oscuro por defecto y claro) mediante variables CSS; la elección se alterna con un botón en la barra superior. En el prototipo no se guarda entre visitas; en la versión final conviene recordarla en el navegador.
- Barra de navegación fija en todas las páginas públicas.
- Detalle de estilo en el documento 05 (sección "Estilo Ágora aplicado a todas las páginas").
