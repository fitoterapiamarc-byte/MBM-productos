# Operativa MBM — borrador de trabajo

No publicar la tienda ni recibir pagos hasta resolver los puntos pendientes. Este repositorio es público: nunca guardar aquí datos de clientes, facturas, credenciales ni datos bancarios.

## Flujo de pedidos
1. El cliente prepara el carrito y envía la solicitud mediante su aplicación de correo. La referencia de la solicitud no equivale a una factura ni a un pedido aceptado.
2. MBM comprueba existencias, dirección de entrega peninsular, etiquetado, impuestos y precio total. Responde con presupuesto y condiciones aplicables.
3. Cuando se habilite el cobro, confirmar el pedido y comprobar el abono efectivo antes de preparar el envío. No fiarse únicamente de capturas de pago.
4. Emitir factura conforme al régimen fiscal aplicable, con numeración correlativa independiente de las referencias de solicitud. Conservarla en un sistema privado.
5. Preparar el paquete, registrar lote y caducidad de cada referencia, contratar transporte y comunicar seguimiento al cliente.
6. Registrar entrega e incidencias; gestionar devoluciones y reembolsos conforme a la normativa.

## Registro privado de pedidos (campos propuestos)
Referencia; fecha; estado; productos y unidades; importe productos; transporte cobrado; total; impuestos; estado de cobro; fecha de cobro; número factura; coste real de envío; transportista; seguimiento; lote y caducidad; fecha expedición; fecha entrega; incidencia.
Mantener los datos de identificación y envío en el sistema privado de gestión, con acceso limitado. No incluirlos en GitHub.

## Pruebas de aceptación
- Carrito vacío: subtotal y envío 0,00 €; solicitud deshabilitada.
- 1 Confiavit: 15,90 + 3,50 = 19,40 €.
- 1 creatina: 16,90 + 3,50 = 20,40 €.
- 1 de cada: 32,80 + 3,50 = 36,30 €.
- 2 Confiavit: 31,80 + 3,50 = 35,30 €.
- Quitar todas las unidades: envío vuelve a cero.
- CP 08303 permitido; 07001, 35001, 38001, 51001 y 52001 rechazados.
- Comprobar navegación móvil, teclado, enlaces legales y correo generado sin enviar datos reales.
- No solicitar tarjeta, Bizum ni transferencias en pruebas.

## Antes de publicar
- Elegir alojamiento apto para comercio electrónico (GitHub Pages no permite utilizarlo como alojamiento de una tienda destinada principalmente a transacciones).
- Confirmar titular, NIF, domicilio, privacidad, proveedores y cookies; verificar condiciones de contratación, información alimentaria obligatoria antes de compra, impuestos y plazos de entrega.
- Confirmar inventario, tarifa de transporte, facturación, costes/dirección de devolución y medios de pago.
- Realizar prueba de extremo a extremo y decidir cómo recibir pedidos de forma fiable sin depender de un cliente de correo.
