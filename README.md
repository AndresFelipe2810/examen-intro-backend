# Tienda de libros

Este es el resultado tras analizar la base de datos inicial y aplicar lo aprendido en clase. A continuación, presento una base de datos que gestiona el inventario, las ventas y los clientes de una librería.

## Contenido

1. [Normalización paso a paso hasta 3FN](01-normalizacion.md)
2. [Diagrama conceptual E-R](02-conceptual-er/diagrama.png) (editable en draw.io)
3. [Diagrama UML E-R](03-uml-er/diagrama.png) (editable en PlantUML)

## Diagrama conceptual E-R

![Diagrama conceptual E-R](02-conceptual-er/diagrama.png)

### Relaciones y cardinalidades

![Relaciones y cardinalidades](img/relaciones.png)

## Diagrama UML E-R

![Diagrama UML E-R](03-uml-er/diagrama.png)

## Decisiones que tomé

1. Usé el ISBN como clave primaria de `libro` (en clase se dijo que este era como un identificador), porque ya es único por edición y no necesitaba inventar otro id, era innecesario.
2. El correo del cliente es único pero no lo puse como PK, porque una persona puede cambiar de correo, y esto fue algo que tambien se menciono en clase. Para eso está `id_cliente`.
3. Las relaciones N:M (`contiene` y `escribe`) las resolví con tablas intermedias: `detalle_pedido` y `libro_autor`. Por eso en el conceptual hay 8 entidades y en el UML hay 10 tablas, mucho más ordenado.
4. Separé `precio` de `precio_unitario`. Uno es lo que cuesta el libro hoy y el otro lo que costaba cuando se vendió; si no, al subir un precio me cambiarían las ventas pasadas, algo que dañaria la base de datos.
5. Separé `transaccion` de `pedido`, porque un pedido puede existir sin estar pagado. `id_pedido` es `UNIQUE` ahí, para que haya máximo una transacción por pedido.
6. Dejé `monto` en la transacción porque es lo que realmente se cobró, y podría ser diferente a la suma del pedido (por un descuento o un envío, etc).
7. Editorial, categoría y método de pago tienen su propia tabla, así no termino con el mismo nombre escrito de tres formas.

## Restricciones

- `precio`, `precio_unitario`, `monto` y `stock` no pueden ser negativos.
- `cantidad` tiene que ser mayor que 0.
- No puede haber dos clientes con el mismo `correo`.
- Todo libro tiene una editorial, una categoría y al menos un autor.
- Todo pedido tiene un cliente y al menos un libro.
- Toda transacción pertenece a un pedido y tiene un método de pago.

<br />
