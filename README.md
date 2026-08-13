1. ¿Por qué usaste LEFT JOIN para la Consulta 1 y no INNER JOIN? ¿Qué se perdería si usaras INNER JOIN?
Usé LEFT JOIN porque necesitaba ver todos los productos del catálogo, incluso los que nunca se vendieron. Si usaba INNER JOIN, esos productos (108 y 109) directamente desaparecerían del resultado porque INNER JOIN solo muestra filas donde hay coincidencia en ambas tablas.

2. ¿Por qué usaste RIGHT JOIN para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?
Puse productos a la izquierda (en el FROM) y ventas a la derecha (en el RIGHT JOIN), porque en un RIGHT JOIN la tabla de la derecha es la que se muestra completa. Necesitaba ver todas las ventas, incluso las que tienen un producto_id que no existe en el catálogo.

3. ¿Qué representan los valores NULL en cada resultado? Explicá con un ejemplo concreto de los datos qué significa que venta_id sea NULL en la Consulta 1 y que producto_id de productos sea NULL en la Consulta 2.
En la Consulta 1, un NULL en venta_id significa que ese producto nunca fue vendido — por ejemplo, los productos 108 (Hub USB-C) y 109 (Parlante Bluetooth). En la Consulta 2, un NULL en producto_stock significa que la venta hace referencia a un producto que no existe en el catálogo — es el caso de la venta_id 10, cargada con producto_id 999, que probablemente sea un error de carga de datos.

4. ¿Cuándo usarías FULL OUTER JOIN en un caso real de negocio?
Lo usaría cuando necesito una auditoría completa que no pierda información de ninguna de las dos tablas, por ejemplo para detectar al mismo tiempo productos sin movimiento y ventas mal cargadas, sin tener que correr dos consultas separadas.
