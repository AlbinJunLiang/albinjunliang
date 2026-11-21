## Measures


### 1 - Sum of a column (agregattion)✅

```dax
total_ventas = sum(fact_ventas[Subtotal])
```
- 5.0 + 6 + 10.5 + 3.2 + 8

**Result: ₡32,700**

### 2 - Multiply and then sum

It is necessary if you do not have a multiplied column "Subtotal".

| idProducto | Precio unitario | Cantidad | Subtotal |
| ---------- | --------------- | -------- | -------- |
| 101        | ₡2,500          | 2        | ₡5,000   |
| 102        | ₡1,200          | 5        | ₡6,000   |
| 103        | ₡3,500          | 3        | ₡10,500  |
| 104        | ₡800            | 4        | ₡3,200   |
| 105        | ₡4,000          | 2        | ₡8,000   |

```dax

total_ventas2 = 
SUMX(
    fact_ventas, 
    fact_ventas[Cantidad] * fact_ventas[Precio_Unitario]
    )
```

- 2,500 * 2 = 5
- 1,200 * 5 = 6
- 3,500 * 3 = 10,5
- 800 * 4 = 3.2
- 4 * 2 = 8


**Result: ₡32,700**

### 3 - Related measures (bring a column from another table)

What happen if the current tabla does not exist the column *subtotal* and *precio unitario*:


#### **dim_producto**

| idProducto | Nombre    | PrecioUnitario |
| ---------- | --------- | -------------- |
| 1          | Laptop    | ₡350,000       |
| 2          | Mouse     | ₡8,000         |
| 3          | Teclado   | ₡15,000        |
| 4          | Monitor   | ₡120,000       |
| 5          | Audífonos | ₡12,000        |

#### **fact_ventas**

| idVenta | idProducto | Cantidad | 
| ------- | ---------- | -------- | 
| 101     | 1          | 2        | 
| 102     | 2          | 3        | 
| 103     | 3          | 1        | 
| 104     | 4          | 2        | 
| 105     | 5          | 4        | 

**Relación:** `Ventas.idProducto` → `Productos.idProducto`.


- Only works if both table are related and when you are working
in one-to-many relation.

**Solution**
```dax

total ventas con related = SUMX(fact_ventas, fact_ventas[Cantidad] * RELATED(dim_productos[Precio_Unitario]))

```

### - Related tables measure  
If you wanted to know the units sold per product using the sales table

- You use RELATEDTABLES when is Many-to-one.

```
Unidades vendidas = SUMX(RELATEDTABLE(fact_ventas), fact_ventas[Cantidad])
```

Another example 
```



```

