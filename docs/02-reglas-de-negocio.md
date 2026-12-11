# Xalafest: reglas de negocio

## 1. Mesas
- Mesa rectangular de 2.20 m de largo.
- Cada emprendimiento recibe 2 sillas. Una mesa compartida por dos emprendimientos tiene 4.
- El evento dura 2 días.
- Un expositor puede reservar varias mesas.
- La información del expositor y del emprendimiento se guarda y se reutiliza en nuevas reservas y ediciones.

## 2. Modalidades y precios (edición de prueba, pesos mexicanos)
| Modalidad | Precio | Anticipo sugerido (50 %) |
|---|---|---|
| Mesa completa, 2 días | $1,500 | $750 |
| Mesa completa, 1 día | $750 | $375 |
| Media mesa, 2 días | $750 | $375 |

- No se ofrece media mesa por 1 día.
- Los precios cambian según la edición y deben poder configurarse sin modificar el código.
- Cada reserva conserva el precio de lista vigente al momento de registrarse.

## 3. Descuentos
- Se permiten descuentos por reserva, en pesos.
- Precio total = precio de lista − descuento.
- El descuento debe ser menor al precio de lista y no puede dejar el total por debajo de lo ya pagado.
- El anticipo sugerido (50 %) se calcula sobre el precio total.

## 4. Ocupación
Cada mesa puede tener una de estas combinaciones:
- Una mesa completa por 2 días.
- Hasta dos reservas de mesa completa por 1 día, en días distintos.
- Hasta dos reservas de media mesa por 2 días. No se distingue lado A o B.

La app debe impedir reservas que se traslapen. No se combinan, en una misma mesa, mesa completa por 1 día y media mesa.

Al registrar una reserva, el formulario ofrece solo las modalidades y los días que siguen disponibles en esa mesa. Una media mesa por 2 días permite registrar a otro expositor en la otra mitad. Una mesa completa por 1 día permite otra reserva de mesa completa solo en el otro día.

## 5. Pagos
- Se realizan por transferencia, fuera de la app.
- El administrador general y los editores registran y modifican pagos y cantidades.
- Toda reserva se registra con un anticipo, que es obligatorio. Se sugiere el 50 %, pero se acepta cualquier cantidad mayor a cero, incluso el pago total, sin superar el precio total.
- Al registrar la reserva con su anticipo, la mesa queda apartada. No existen reservas sin pago.
- Faltante = precio total − pagos registrados.
- Los pagos se registran dentro de cada reserva, que ya incluye los datos del expositor. Un expositor con varias mesas tiene un pago o más por cada reserva.
- El saldo se liquida a más tardar 7 días naturales antes de la fecha del evento (primer día).
- Si hay atraso, la app lo señala, pero **no cancela la reserva**. El administrador general o un editor decide.

## 6. Devoluciones
Solo proceden si:
- El evento se cancela por cualquier motivo.
- El cliente la solicita con al menos 7 días naturales de anticipación a la fecha del evento (primer día).

Se devuelve todo lo pagado. El administrador general o un editor registra la devolución y libera la mesa.

## 7. Registros archivados
- Eliminar una reserva o un pago no lo borra: lo envía a Archivados, con quién lo hizo y cuándo.
- Un registro archivado no cuenta en totales ni bloquea mesas.
- Un registro archivado puede restaurarse, siempre que no genere un traslape.

## 8. Estados de una reserva
- **Apartada:** tiene anticipo y le falta saldo.
- **Liquidada (pagada):** el total está cubierto.
- **Atrasada:** le falta saldo y faltan menos de 7 días naturales para el evento.
- **Cancelada:** se devolvió lo pagado y la mesa se liberó. La reserva permanece visible con ese estado y no se archiva.
