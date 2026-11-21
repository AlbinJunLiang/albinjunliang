# Dax annotations


[1 - Star Schema](modelo-estrella.md)

[2 - Measures](measures.md)

[2 - Generate table with dax](calculated-tables.md)

[3- COUNT ROWS](#count-rows)

[4- Generate new table with calculated table filtered](#calculatetable)

[4-CALCULATED FUNCTION()]




## COUNT ROWS

```
Cantidad de filas = COUNTROWS(tabla)

# Count unique values
# option 1
total de filas categorias unicas = COUNTROWS(VALUES(categoria[columna]))

# option 2
total de filas categorias unicas = DISTINCTCOUNT(categoria[columna])
```

## CALCULATETABLE

```
mayores a 60 = CALCULATETABLE(tabla, tabla[columna] > 60)
```

## Get distinct values 

```
categorias unicas = VALUES(categoria[columna])
```

## CALCULATE
```
CALCULATE ([MI_FUNCION],
tabla[columna] > "condición"
)
```

Ejemplo

```
CALCULATE ([],
tabla[columna] > "condición"
)
```

Real application

```
# Funcion original
total_ventas2 = 
SUMX(
    fact_ventas, 
    fact_ventas[Cantidad] * fact_ventas[Precio_Unitario]
    )


# Menos eficiente
Monto de ventas de hamburguesa = 
SUMX(FILTER(fact_ventas, RELATED(dim_productos[ID_Producto])=26
), fact_ventas[Cantidad]*fact_ventas[Precio_Unitario]
)

# More efficiently

total ventas de hamburguesa = CALCULATE([total_ventas2], fact_ventas[ID_Producto]=26)

```
