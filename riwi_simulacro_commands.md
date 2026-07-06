# 📘 Simulacro RIWI – Guía de Comandos SQL

> **Objetivo**: Tener a mano una referencia rápida de los comandos SQL (DDL, DML, consultas, transacciones, vistas, etc.) que pueden aparecer en el simulacro y ejemplos de uso práctico.

---

## 📚 Índice
1. [Comandos DDL (Definición de Datos)](#ddl)
2. [Comandos DML (Manipulación de Datos)](#dml)
3. [Consultas SELECT avanzadas](#consultas)
4. [Vistas y Materialized Views](#vistas)
5. [Transacciones y Savepoints](#transacciones)
6. [Control de Esquema y Seguridad](#control)
7. [Utilidades auxiliares (CHECK, DEFAULT, INDEX, SEQUENCE)](#utilidades)

---

<a name="ddl"></a>
## 1️⃣ DDL – Lenguaje de Definición de Datos
| Acción | Sintaxis básica | Ejemplo con prefijo **riwi_** | Comentario |
|--------|----------------|-------------------------------|------------|
| **CREATE DATABASE** | `CREATE DATABASE nombre_db;` | `CREATE DATABASE riwi_supply;` | Crea una base de datos nueva. |
| **DROP DATABASE** | `DROP DATABASE IF EXISTS nombre_db;` | `DROP DATABASE IF EXISTS riwi_supply;` | Elimina la BD (usa `IF EXISTS` para evitar error). |
| **CREATE SCHEMA** | `CREATE SCHEMA nombre_schema;` | `CREATE SCHEMA riwi;` | Agrupa objetos dentro de la BD. |
| **CREATE TABLE** | ```sql
CREATE TABLE riwi_tabla (
    id SERIAL PRIMARY KEY,
    columna1 TIPO NOT NULL,
    columna2 TIPO,
    CONSTRAINT nombre UNIQUE (columna1)
);
``` | ```sql
CREATE TABLE riwi_categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT
);
``` | Define una tabla con sus columnas y restricciones. |
| **ALTER TABLE – ADD COLUMN** | `ALTER TABLE riwi_tabla ADD COLUMN nueva_col VARCHAR(120) UNIQUE;` | `ALTER TABLE riwi_suppliers ADD COLUMN email VARCHAR(120) UNIQUE;` | Añade una columna nueva. |
| **ALTER TABLE – DROP COLUMN** | `ALTER TABLE riwi_tabla DROP COLUMN columna;` | `ALTER TABLE riwi_warehouses DROP COLUMN address;` | Elimina una columna (cuidado con datos). |
| **ALTER TABLE – ALTER COLUMN** | `ALTER TABLE riwi_tabla ALTER COLUMN col TYPE NUEVO_TIPO;` | `ALTER TABLE riwi_warehouses ALTER COLUMN address TYPE TEXT;` | Cambia tipo o atributos de una columna. |
| **DROP TABLE** | `DROP TABLE IF EXISTS riwi_tabla;` | `DROP TABLE IF EXISTS riwi_temp_data;` | Elimina tabla (usa `IF EXISTS`). |
| **CREATE INDEX** | `CREATE INDEX idx_nombre ON riwi_tabla(columna);` | `CREATE INDEX idx_supplier_city ON riwi_suppliers(city_id);` | Mejora la velocidad de búsquedas. |
| **CREATE SEQUENCE** | `CREATE SEQUENCE riwi_seq START 1 INCREMENT 1;` | `CREATE SEQUENCE riwi_product_seq;` | Genera valores autoincrementales (alternativa a `SERIAL`). |
| **DROP INDEX** | `DROP INDEX IF EXISTS idx_nombre;` | `DROP INDEX IF EXISTS idx_supplier_city;` | Elimina índice. |
| **COMMENT ON** | `COMMENT ON TABLE riwi_tabla IS 'Descripción de la tabla';` | `COMMENT ON COLUMN riwi_suppliers.email IS 'Correo de contacto del proveedor';` | Documenta objetos del esquema. |

---
<a name="dml"></a>
## 2️⃣ DML – Lenguaje de Manipulación de Datos
| Acción | Sintaxis básica | Ejemplo | Comentario |
|--------|----------------|---------|------------|
| **INSERT INTO** | ```sql
INSERT INTO riwi_tabla (col1, col2, col3)
VALUES (valor1, valor2, valor3);
``` | ```sql
INSERT INTO riwi_suppliers (name, nit, city_id, email)
VALUES ('TecnoPartes Ltda', '700345678-5', 3, 'tecnopartes@empresa.com');
``` | Añade una fila. Use `RETURNING id` para obtener PK. |
| **INSERT … SELECT** | ```sql
INSERT INTO riwi_dest (col1, col2)
SELECT colA, colB FROM riwi_origen WHERE condición;
``` | Copia datos entre tablas. |
| **UPDATE** | ```sql
UPDATE riwi_tabla
SET columna = nuevo_valor
WHERE condición;
``` | ```sql
UPDATE riwi_suppliers
SET email = 'nuevo_email@distribuidora.com', name = 'Distribuidora Electrónica Medellín'
WHERE id = 2;
``` | Modifica filas existentes. |
| **DELETE** | `DELETE FROM riwi_tabla WHERE condición;` | `DELETE FROM riwi_inv_movs WHERE movement_type = 'EGRESO' AND movement_date < '2023-01-01';` | Elimina filas; use `RETURNING *` para ver lo borrado. |
| **TRUNCATE** | `TRUNCATE TABLE riwi_tabla RESTART IDENTITY;` | Vacía la tabla y reinicia secuencias. |
| **MERGE (UPSERT)** | ```sql
INSERT INTO riwi_tabla (id, col)
VALUES (1, 'val')
ON CONFLICT (id) DO UPDATE SET col = EXCLUDED.col;
``` | Realiza inserción o actualización según conflicto de clave única. |

---
<a name="consultas"></a>
## 3️⃣ Consultas SELECT avanzadas
### 3.1 SELECT simple y con alias
```sql
SELECT p.name AS producto, c.name AS categoria, p.unit_of_measure, p.stock
FROM riwi_products p
JOIN riwi_categories c ON p.category_id = c.id;
```
### 3.2 JOINs
| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **INNER JOIN** | Solo filas que coinciden en ambas tablas. | `... FROM riwi_products p INNER JOIN riwi_categories c ON p.category_id = c.id` |
| **LEFT JOIN** | Todas las filas de la izquierda + coincidencias de la derecha. | `LEFT JOIN riwi_suppliers s ON p.supplier_id = s.id` |
| **RIGHT JOIN** | Todas las filas de la derecha + coincidencias de la izquierda. | Similar al LEFT pero invertido. |
| **FULL OUTER JOIN** | Todas las filas de ambas tablas. | `FULL JOIN ...` |
| **CROSS JOIN** | Producto cartesiano. | `CROSS JOIN ...` |
### 3.2.1 Ejemplos de INNER JOIN

#### a) Join básico entre productos y categorías
```sql
SELECT p.id, p.name, c.name AS categoria
FROM riwi_products p
INNER JOIN riwi_categories c
    ON p.category_id = c.id;
```

#### b) Join con filtro adicional
```sql
SELECT p.id, p.name, c.name AS categoria
FROM riwi_products p
INNER JOIN riwi_categories c
    ON p.category_id = c.id
WHERE c.name = 'Electrónica';
```

#### c) Join de tres tablas (productos, categorías y proveedores)
```sql
SELECT p.name AS producto, c.name AS categoria, s.name AS proveedor
FROM riwi_products p
INNER JOIN riwi_categories c
    ON p.category_id = c.id
INNER JOIN riwi_suppliers s
    ON p.supplier_id = s.id;
```

#### d) Join con agregación (stock total por categoría)
```sql
SELECT c.name AS categoria, SUM(p.stock) AS stock_total
FROM riwi_products p
INNER JOIN riwi_categories c
    ON p.category_id = c.id
GROUP BY c.name
ORDER BY stock_total DESC;
```

#### e) Join con subconsulta (productos con más de 10 unidades en stock)
```sql
SELECT p.id, p.name, c.name AS categoria
FROM riwi_products p
INNER JOIN riwi_categories c
    ON p.category_id = c.id
WHERE p.id IN (
    SELECT product_id
    FROM riwi_inventory
    GROUP BY product_id
    HAVING SUM(quantity) > 10
);
```

---

### 3.3 Agrupación y filtrado
```sql
SELECT p.name, c.name, SUM(d.quantity) AS total_unidades
FROM riwi_purch_detail d
JOIN riwi_products p ON d.product_id = p.id
JOIN riwi_categories c ON p.category_id = c.id
GROUP BY p.name, c.name
HAVING SUM(d.quantity) > 100
ORDER BY total_unidades DESC;
```
### 3.4 Subconsultas y CTE
#### Subconsulta en FROM
```sql
SELECT sub.prod_id, sub.total
FROM (
    SELECT product_id AS prod_id, SUM(quantity) AS total
    FROM riwi_purch_detail
    GROUP BY product_id
) sub
WHERE sub.total = (SELECT MAX(total) FROM (
    SELECT SUM(quantity) AS total FROM riwi_purch_detail GROUP BY product_id
) x);
```
#### CTE (WITH)
```sql
WITH stock_por_bodega AS (
    SELECT w.name AS bodega, SUM(m.quantity * p.unit_price) AS valor_total
    FROM riwi_inv_movs m
    JOIN riwi_products p ON m.product_id = p.id
    JOIN riwi_warehouses w ON m.warehouse_id = w.id
    WHERE m.movement_type = 'ENTRADA'
    GROUP BY w.name
    HAVING SUM(m.quantity * p.unit_price) > 500000
)
SELECT * FROM stock_por_bodega ORDER BY valor_total DESC;
```
---
<a name="vistas"></a>
## 4️⃣ Vistas y Materialized Views
### 4.1 CREATE VIEW (virtual)
```sql
CREATE VIEW vw_riwi_stock_by_product AS
SELECT p.name AS producto, c.name AS categoria, p.unit_of_measure, p.stock
FROM riwi_products p
JOIN riwi_categories c ON p.category_id = c.id;
```
### 4.2 CREATE MATERIALIZED VIEW (persistida)
```sql
CREATE MATERIALIZED VIEW mv_riwi_stock AS
SELECT p.id, p.name, SUM(m.quantity) AS stock_actual
FROM riwi_products p
LEFT JOIN riwi_inv_movs m ON p.id = m.product_id
GROUP BY p.id, p.name;
```
*Refrescar*: `REFRESH MATERIALIZED VIEW mv_riwi_stock;`
---
<a name="transacciones"></a>
## 5️⃣ Transacciones y Savepoints
```sql
BEGIN;
SAVEPOINT sp_insercion;
INSERT INTO riwi_suppliers (name, nit, city_id) VALUES ('Metales del Pacífico Ltda', '950111222-3', 4);
-- Simular error del producto
-- Si el producto ya existe, revertimos al savepoint anterior (simula con un comentario).
SAVEPOINT sp_producto;
-- intento de inserción del producto (comentado)
-- INSERT INTO riwi_products ...
-- Si falla:
ROLLBACK TO SAVEPOINT sp_producto; -- mantiene la transacción abierta
COMMIT; -- confirma todo lo anterior
```
**Notas**:
- `ROLLBACK;` aborta toda la transacción.
- `ROLLBACK TO SAVEPOINT name;` revierte solo hasta ese punto.
- `COMMIT;` finaliza la transacción.
---
<a name="control"></a>
## 6️⃣ Control de Esquema y Seguridad
| Acción | Sintaxis | Ejemplo |
|--------|----------|---------|
| **GRANT** | `GRANT SELECT, INSERT ON riwi_tabla TO role_name;` | Concede permisos a un rol. |
| **REVOKE** | `REVOKE ALL ON riwi_tabla FROM role_name;` | Revoca permisos. |
| **ALTER ROLE** | `ALTER ROLE lector WITH LOGIN PASSWORD 'pwd';` | Configura un usuario. |
| **SET search_path** | `SET search_path TO riwi, public;` | Cambia el esquema por defecto. |
---
<a name="utilidades"></a>
## 7️⃣ Utilidades auxiliares (CHECK, DEFAULT, TRIGGER, FUNCTION)
### 7.1 CHECK constraint
```sql
ALTER TABLE riwi_products ADD CONSTRAINT chk_price_positive CHECK (unit_price > 0);
```
### 7.2 DEFAULT value
```sql
ALTER TABLE riwi_warehouses ALTER COLUMN stock SET DEFAULT 0;
```
### 7.3 TRIGGER + FUNCTION (ejemplo simple)
```sql
CREATE FUNCTION trg_set_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at := NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_timestamp_before_update
BEFORE UPDATE ON riwi_suppliers
FOR EACH ROW EXECUTE FUNCTION trg_set_timestamp();
```
---

## 🎨 Buenas prácticas visuales y de estilo
* Usa **snake_case** y el prefijo `riwi_` para tablas y columnas.
* Declara claves primarias con `SERIAL` o `GENERATED ALWAYS AS IDENTITY`.
* Mantén los **índices** en columnas frecuentemente filtradas o usadas en joins.
* Documenta tablas/columnas con `COMMENT ON`.
* Siempre escribe **transacciones** cuando modificas varios objetos relacionados.
* Prefiere `INSERT … ON CONFLICT … DO UPDATE` para operaciones de tipo *upsert*.

---

> **Este archivo está pensado como referencia rápida** para el simulacro de la asignatura *Bases de Datos Relacionales* de RIWI. Puedes copiar la sección que necesites y adaptarla a tu caso concreto.

---

*Generado por Antigravity – Asistente de Codificación*
*Generado por Antigravity – Asistente de Codificación*

---

## 8️⃣ Funciones y operadores avanzados

### 8.1 Agregaciones y cálculos
| Función | Descripción | Ejemplo |
|--------|-------------|---------|
| `COUNT(*)` | Cuenta filas | `SELECT COUNT(*) FROM riwi_products;` |
| `COUNT(columna)` | Cuenta valores no nulos | `SELECT COUNT(email) FROM riwi_suppliers;` |
| `AVG(columna)` | Promedio | `SELECT AVG(unit_price) FROM riwi_products;` |
| `SUM(columna)` | Suma total | `SELECT SUM(quantity) FROM riwi_purch_detail;` |
| `MIN(columna)` / `MAX(columna)` | Valor mínimo/máximo | `SELECT MIN(stock), MAX(stock) FROM riwi_products;` |
| `DISTINCT` | Elimina duplicados | `SELECT DISTINCT city_id FROM riwi_suppliers;` |

### 8.2 Funciones de ventana (window functions)
```sql
SELECT
    p.name,
    p.unit_price,
    AVG(p.unit_price) OVER (PARTITION BY c.id) AS avg_price_by_category,
    ROW_NUMBER() OVER (ORDER BY p.stock DESC) AS rank_stock
FROM riwi_products p
JOIN riwi_categories c ON p.category_id = c.id;
```
*Permite cálculos sobre subconjuntos sin agrupar.*

### 8.3 Operadores de conjunto
| Operador | Uso | Ejemplo |
|----------|-----|---------|
| `UNION` | combina resultados distintos | `SELECT name FROM riwi_suppliers UNION SELECT name FROM riwi_customers;` |
| `UNION ALL` | combina incluyendo duplicados | `... UNION ALL ...` |
| `INTERSECT` | filas comunes a ambos conjuntos | `... INTERSECT ...` |
| `EXCEPT` | filas del primer conjunto que no están en el segundo | `... EXCEPT ...` |

### 8.4 Subconsultas escalar y correlacionadas
```sql
SELECT name, (SELECT COUNT(*) FROM riwi_purch_detail d WHERE d.product_id = p.id) AS total_movimientos
FROM riwi_products p
WHERE unit_price > 100;
```

### 8.5 Uso de `CASE` para lógica condicional
```sql
SELECT
    name,
    CASE
        WHEN stock = 0 THEN 'Sin stock'
        WHEN stock < 10 THEN 'Bajo'
        ELSE 'Adecuado'
    END AS estado_stock
FROM riwi_products;
```

---

*Todas las consultas siguen la convención del prefijo **riwi_** y están listas para ejecutar en PostgreSQL.*

---

## 9️⃣ Ejercicios de lógica con subconsultas y manipulación de datos (nivel básico → experto)

### 1️⃣ Nivel Básico – Filtrar proveedores con más de 5 productos
**Problema:** Obtener los nombres de los proveedores que tienen más de 5 productos registrados.
```sql
SELECT s.name
FROM riwi_suppliers s
WHERE (
    SELECT COUNT(*)
    FROM riwi_products p
    WHERE p.supplier_id = s.id
) > 5;
```
*Uso de subconsulta escalar para contar filas relacionados.*

### 2️⃣ Nivel Intermedio – Stock insuficiente por categoría
**Problema:** Listar los nombres de las categorías cuyo stock total (suma de `stock` de sus productos) es menor a 100 unidades.
```sql
SELECT c.name
FROM riwi_categories c
WHERE (
    SELECT COALESCE(SUM(p.stock),0)
    FROM riwi_products p
    WHERE p.category_id = c.id
) < 100;
```
*Subconsulta que agrega datos antes de comparar.*

### 3️⃣ Nivel Intermedio‑alto – Productos sin movimiento de inventario en los últimos 30 días
**Problema:** Mostrar los productos que no tuvieron ninguna entrada o salida en el último mes.
```sql
SELECT p.id, p.name
FROM riwi_products p
WHERE NOT EXISTS (
    SELECT 1
    FROM riwi_inv_movs m
    WHERE m.product_id = p.id
      AND m.movement_date >= CURRENT_DATE - INTERVAL '30 days'
);
```
*Subconsulta correlacionada con `NOT EXISTS` y filtro por fecha.*

### 4️⃣ Nivel Avanzado – Proveedores con el mayor número de productos por cada ciudad
**Problema:** Para cada ciudad, obtener el proveedor que tiene la mayor cantidad de productos.
```sql
WITH prov_counts AS (
    SELECT s.id, s.name, s.city_id,
           COUNT(p.id) AS prod_cnt
    FROM riwi_suppliers s
    LEFT JOIN riwi_products p ON p.supplier_id = s.id
    GROUP BY s.id, s.name, s.city_id
), max_per_city AS (
    SELECT city_id, MAX(prod_cnt) AS max_cnt
    FROM prov_counts
    GROUP BY city_id
)
SELECT pc.city_id, pc.name AS proveedor, pc.prod_cnt
FROM prov_counts pc
JOIN max_per_city mc ON pc.city_id = mc.city_id AND pc.prod_cnt = mc.max_cnt;
```
*CTE con agregación y join para obtener máximos por grupo.*

### 5️⃣ Nivel Experto – Ranking dinámico de productos por margen de utilidad mensual
**Problema:** Calcular el margen de utilidad (ventas – costo) por producto para cada mes y asignar un ranking dentro de su categoría.
```sql
WITH monthly_sales AS (
    SELECT p.id AS product_id,
           p.category_id,
           DATE_TRUNC('month', m.movement_date) AS mes,
           SUM(m.quantity * p.unit_price) AS ingresos,
           SUM(m.quantity * p.unit_cost)  AS costo
    FROM riwi_inv_movs m
    JOIN riwi_products p ON m.product_id = p.id
    WHERE m.movement_type = 'ENTRADA'
    GROUP BY p.id, p.category_id, mes
), margin AS (
    SELECT product_id, category_id, mes,
           (ingresos - costo) AS margen
    FROM monthly_sales
)
SELECT product_id,
       category_id,
       mes,
       margen,
       RANK() OVER (PARTITION BY category_id, mes ORDER BY margen DESC) AS ranking
FROM margin;
```
*Combina CTE, cálculos de agregación y función de ventana `RANK()` para generar un ranking por categoría y mes.*

---
## 10️⃣ Consultas SQL adicionales (con ejemplos)

#### 10.1 `SELECT DISTINCT`
**Descripción:** Elimina filas duplicadas.
```sql
SELECT DISTINCT city_id FROM riwi_suppliers;
```
*Útil cuando solo necesitas valores únicos.*

#### 10.2 `EXISTS` (subconsulta correlacionada)
**Descripción:** Retorna filas cuando la subconsulta devuelve al menos un registro.
```sql
SELECT s.name
FROM riwi_suppliers s
WHERE EXISTS (
    SELECT 1 FROM riwi_products p WHERE p.supplier_id = s.id
);
```
*Usado para comprobar existencia sin devolver columnas extra.*

#### 10.3 `IN` con subconsulta
**Descripción:** Filtra según un conjunto devuelto por otra consulta.
```sql
SELECT name FROM riwi_products
WHERE category_id IN (
    SELECT id FROM riwi_categories WHERE name = 'Electrónica'
);
```
*Compara contra varios valores de una lista.*

#### 10.4 `UNION` / `UNION ALL`
**Descripción:** Combina resultados de dos consultas.
```sql
SELECT name FROM riwi_suppliers
UNION
SELECT name FROM riwi_customers;  -- elimina duplicados
```
```sql
SELECT name FROM riwi_suppliers
UNION ALL
SELECT name FROM riwi_customers;  -- conserva duplicados
```

#### 10.5 `INTERSECT`
**Descripción:** Devuelve filas comunes a ambas consultas.
```sql
SELECT name FROM riwi_suppliers
INTERSECT
SELECT name FROM riwi_customers;
```

#### 10.6 `EXCEPT`
**Descripción:** Filas de la primera consulta que no aparecen en la segunda.
```sql
SELECT name FROM riwi_suppliers
EXCEPT
SELECT name FROM riwi_customers;
```

#### 10.7 `ORDER BY … LIMIT / OFFSET`
**Descripción:** Ordena y pagina resultados.
```sql
SELECT name, unit_price FROM riwi_products
ORDER BY unit_price DESC
LIMIT 10 OFFSET 20;
```

#### 10.8 `GROUP BY … HAVING` (variación avanzada)
**Descripción:** Agrupa y filtra grupos.
```sql
SELECT city_id, COUNT(*) AS total
FROM riwi_suppliers
GROUP BY city_id
HAVING COUNT(*) > 5;
```

#### 10.9 `GROUPING SETS` (ROLLUP/CUBE)
**Descripción:** Obtiene subtotales y totales en una sola consulta.
```sql
SELECT city_id, category_id, SUM(stock) AS total_stock
FROM riwi_products
GROUP BY GROUPING SETS ((city_id, category_id), (city_id), ());
```

#### 10.10 `LATERAL`
**Descripción:** Permite usar una subconsulta que referencia columnas de la fila externa.
```sql
SELECT s.name, i.qty
FROM riwi_suppliers s,
LATERAL (
    SELECT SUM(quantity) AS qty FROM riwi_inv_movs m WHERE m.supplier_id = s.id
) i;
```

#### 10.11 `INSERT … ON CONFLICT … DO UPDATE` (UPSERT completo)
```sql
INSERT INTO riwi_products (id, name, stock)
VALUES (1, 'Nuevo', 10)
ON CONFLICT (id) DO UPDATE SET stock = riwi_products.stock + EXCLUDED.stock;
```

#### 10.12 `INSERT … SELECT`
```sql
INSERT INTO riwi_archived_products (id, name)
SELECT id, name FROM riwi_products WHERE discontinued = true;
```

#### 10.13 `UPDATE … FROM` (join‑based update)
```sql
UPDATE riwi_products p
SET supplier_id = s.id
FROM riwi_suppliers s
WHERE p.name = s.name;
```

#### 10.14 `DELETE … USING` (join‑based delete)
```sql
DELETE FROM riwi_products p
USING riwi_suppliers s
WHERE p.supplier_id = s.id AND s.inactive = true;
```

#### 10.15 `TRUNCATE … RESTART IDENTITY CASCADE`
```sql
TRUNCATE TABLE riwi_temp_data RESTART IDENTITY CASCADE;
```

#### 10.16 `EXPLAIN ANALYZE`
```sql
EXPLAIN ANALYZE SELECT * FROM riwi_products WHERE stock > 0;
```
*Muestra el plan de ejecución y métricas de rendimiento.*

#### 10.17 `SET` / `SHOW`
```sql
SET search_path TO riwi, public;
SHOW search_path;
```

#### 10.18 `COMMENT ON`
```sql
COMMENT ON COLUMN riwi_products.stock IS 'Cantidad disponible en inventario';
```

#### 10.19 `GRANT` / `REVOKE`
```sql
GRANT SELECT, INSERT ON riwi_products TO role_reader;
REVOKE ALL ON riwi_products FROM role_reader;
```

#### 10.20 `CREATE FUNCTION` (scalar)
```sql
CREATE FUNCTION riwi_get_stock(p_id INT) RETURNS INT AS $$
    SELECT stock FROM riwi_products WHERE id = p_id;
$$ LANGUAGE sql;
```

#### 10.21 `CREATE TRIGGER` (AFTER INSERT example)
```sql
CREATE FUNCTION riwi_log_insert() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO riwi_log(table_name, operation, ts) VALUES ('riwi_products', 'INSERT', NOW());
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log_product AFTER INSERT ON riwi_products
FOR EACH ROW EXECUTE FUNCTION riwi_log_insert();
```

---
