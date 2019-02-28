- Si en el cuadro de búsqueda de invoices se introduce un número de teléfono de un cliente, se recupera la lista de facturas asociadas a él correctamente
- Si en el cuadro de búsqueda de invoices se introducen dos fechas, se recupera la lista de todas las facturas de todos los clientes entre esas dos fechas.
- Si en el cuadro de búsqueda de invoices se introduce el número de teléfono de un cliente y dos fechas, se muestra la lista de todas las facturas asociadas a ese cliente entre esas dos fechas.

<img width="553" alt="esbozo-pantallas-pruebas_aceptacion1" src="https://user-images.githubusercontent.com/26636857/53583821-9ac68700-3b82-11e9-94b4-38c114f6fab6.png">

- Si sobre la lista de facturas se pulsa sobre el botón de imprimir factura, se recupera el pdf de esa factura (se puede descargar) con base, tax, fecha e id.
- Si pulsamos en el botón de editar de la factura se abre un diálogo que pide confirmación para la emisión de una factura negativa, si se confirma, pregunta si es total o parcial,se puede elegir el valor negativo (conjunto de base más impuesto), el cual nunca será superior al de la factura original positiva. Además, la suma de los valores absolutos de las facturas negativas parciales nunca será superior al de la factura original positiva.
- Si ha aceptado general una factura negativa, ya sea total o parcial, el pdf de factura negativa se descargará y presentará la fecha de emisión actual, el valor negativo elegido y la identificación de cliente y de ticket.

<img width="336" alt="esbozo-pantallas-pruebas_aceptacion2" src="https://user-images.githubusercontent.com/26636857/53583826-9c904a80-3b82-11e9-9ce2-6460aef7d6d3.png">

