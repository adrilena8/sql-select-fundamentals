# TechStore — Consultas Básicas SELECT

## Descripción del proyecto

Este repositorio contiene una práctica de SQL orientada a la extracción y presentación de datos mediante consultas SELECT.

El ejercicio se desarrolla sobre la tabla `sales` de TechStore y tiene como objetivo aprender a seleccionar columnas específicas, explorar la estructura de una tabla y utilizar alias para mejorar la legibilidad de los resultados.

## Consultas desarrolladas

El archivo `consultas_basicas.sql` contiene tres consultas:

1. **Exploración general:** utiliza `SELECT *` para visualizar todas las columnas de la tabla `sales`.
2. **Selección específica:** recupera únicamente `customer_id`, `product_id` y `total_amount`, según las necesidades del equipo de finanzas.
3. **Selección con alias:** utiliza `AS` para presentar los nombres de las columnas en español: `fecha_pedido`, `nombre_producto` y `cantidad_unidades`.

## Documentación conceptual

### 1. ¿Por qué es mala práctica usar SELECT * en producción?

Utilizar `SELECT *` en entornos de producción generalmente no es una buena práctica porque puede generar problemas de rendimiento, mantenimiento y seguridad.

- **Rendimiento:** al solicitar todas las columnas, la base de datos puede recuperar información que realmente no necesitamos. Esto aumenta el volumen de datos transferidos y puede consumir recursos innecesariamente, especialmente en tablas grandes.
- **Mantenibilidad:** si la estructura de una tabla cambia y se agregan nuevas columnas, una consulta con `SELECT *` también comenzará a devolverlas, aunque no sean necesarias. Esto puede afectar procesos o reportes que dependen de una estructura de resultados específica.
- **Seguridad:** solicitar todas las columnas puede exponer información que no debería estar disponible para determinados usuarios o procesos, como datos personales o información confidencial.

Por ejemplo, si el equipo de finanzas solamente necesita conocer el cliente, el producto y el importe de una venta, es más eficiente utilizar:

```sql
SELECT customer_id, product_id, total_amount
FROM sales;
```

En lugar de:

```sql
SELECT *
FROM sales;
```

`SELECT *` sigue siendo útil durante la exploración inicial de una tabla, cuando queremos conocer su estructura y los datos disponibles. Sin embargo, para consultas habituales y reportes de producción es preferible especificar las columnas necesarias.

### 2. ¿Por qué son importantes los alias para un stakeholder no técnico?

Los alias permiten asignar nombres alternativos a las columnas de una consulta utilizando la palabra clave `AS`. Son importantes porque facilitan la interpretación de los resultados por parte de personas que no necesariamente conocen la estructura técnica de la base de datos.

Por ejemplo, el nombre original `total_amount` puede resultar poco intuitivo para alguien del equipo de finanzas. Podemos reemplazarlo por un nombre más claro:

```sql
SELECT total_amount AS monto_total
FROM sales;
```

De esta manera, el resultado mostrará el encabezado `monto_total` en lugar de `total_amount`.

Esto mejora la comunicación entre el equipo de análisis de datos y las áreas de negocio, ya que permite presentar información con nombres descriptivos y fáciles de comprender.

Además, los alias facilitan la preparación de datos para reportes y herramientas de análisis como Excel o Power BI, haciendo que los resultados sean más claros y profesionales.

## Estructura del repositorio

```text
sql-select-fundamentals/
│
├── consultas_basicas.sql
└── README.md
```

## Tecnologías utilizadas

- SQL
- GitHub
