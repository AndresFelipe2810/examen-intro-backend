# Parte 1: Normalización hasta 3FN

En este documento voy a usar dos siglas:

- PK = Primary key (clave primaria)
- FK = Foreign key (clave foránea)

## 0. Tabla inicial (sin normalizar)

![Tabla inicial](00-tabla-inicial/tabla_inicial.png)

### ¿Qué problemas le encontré?

- Redundancia: todos los datos de Juan Pérez están escritos dos veces, una por cada compra.
- Anomalía de actualización: si Juan cambia de teléfono hay que modificar varias filas. Si se olvida una, la base de datos queda contradictoria.
- Anomalía de inserción: no se puede registrar un libro nuevo en el inventario hasta que alguien lo compre, ni un cliente hasta que compre algo.
- Anomalía de eliminación: si se borra la compra de María, se pierden también su información y la de *Orgullo y Prejuicio*.
- No identifica la venta: no hay número de pedido ni cantidad. Si Juan comprara *1984* otra vez, tendríamos dos filas idénticas.

## 1. Primera Forma Normal (1FN)

La regla: cada celda contiene un solo valor (atomicidad), no hay grupos repetitivos y cada fila se identifica con una clave primaria.

¿Qué hice en esta parte?

1. `Cliente` tenía dos datos en uno, así que lo separé en `nombre` y `apellido`.
2. Agregué `id_pedido` para poder identificar cada compra. Asumí que cada fila es un pedido distinto, porque cada una tiene su propio monto.
3. Agregué `cantidad`. En las tres filas el monto es igual al precio, entonces deduje o asumí que se compró 1 unidad.
4. Agregué `precio_unitario`, que es lo que costaba el libro cuando se vendió. `precio` es el precio actual y puede cambiar después.
5. Puse como clave primaria compuesta `id_pedido` + `isbn`, porque un pedido puede tener varios libros y un libro puede estar en varios pedidos.

![Tabla en 1FN](img/1fn.png)

¿Por qué ya está en 1FN? Porque todos los valores son atómicos y cada fila es única. Todavía hay datos repetidos, pero eso lo arreglo en los siguientes pasos.

## 2. Segunda Forma Normal (2FN)

La regla: estar en 1FN y que ningún atributo dependa de solo una parte de la clave primaria.

¿Qué hice en esta parte? Como mi clave es `id_pedido` + `isbn`, me pregunté de qué depende cada dato:

![Dependencias funcionales](img/2fn-dependencias.png)

Hay datos que solo dependen del libro y otros que solo dependen del pedido, así que separé una tabla por cada grupo:

![Tablas en 2FN](img/2fn-tablas.png)

Así los datos de un libro ya no dependen de que alguien lo compre, y en `detalle_pedido` queda solo lo que necesita la clave completa.

## 3. Tercera Forma Normal (3FN)

La regla: estar en 2FN y que ningún atributo que no sea clave dependa de otro que tampoco es clave (dependencias transitivas).

¿Qué hice en esta parte?

1. En `pedido` seguían el nombre y el teléfono de Juan, pero esos datos no son del pedido, son de Juan: `id_pedido` → `correo` → `nombre, apellido, direccion, telefono`. Esa es la dependencia transitiva, así que creé `cliente` y en el pedido dejé solo `id_cliente` como FK.
2. Separé `metodo_pago` y `monto` en `transaccion`, porque el pago es algo distinto del pedido (puedo tener un pedido que todavía no se ha pagado).
3. Pasé `editorial`, `categoria` y `metodo_pago` a sus propias tablas, para escribir cada nombre una sola vez.
4. Un libro puede tener varios autores y un autor varios libros (N:M), entonces creé `autor` y la tabla intermedia `libro_autor`.

Algo a tener en cuenta: con estos datos, la 3FN solo me obligaba a hacer el punto 1 por dependencia transitiva. Los catálogos y los autores aparte son decisiones de diseño que tomé para evitar errores de escritura y permitir libros con varios autores.

### Así quedó

La parte de clientes y ventas:

![Tablas de clientes y ventas en 3FN](img/3fn-ventas.png)

Y la parte del inventario:

![Tablas de inventario en 3FN](img/3fn-inventario.png)

## 4. Resumen

![Resumen de la normalización](img/resumen.png)
