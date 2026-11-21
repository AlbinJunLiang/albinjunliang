## Calculated tables

| idUsuario | Nombre | Apellido  |
| --------- | ------ | --------- |
| 1         | Carlos | Rodríguez |
| 2         | María  | González  |
| 3         | José   | Martínez  |
| 4         | Ana    | Fernández |
| 5         | Luis   | Pérez     |


### 1- Concatenate colum *nombre and apellido* then generate a new column named NombreCompleto.

```
NombreCompleto = ADDCOLUMNS(dim_clientes, "nombre y apellido", dim_clientes[Nombre] & " " & dim_clientes[Apellido])
```


| idUsuario | Nombre | Apellido  | NombreCompleto   |
| --------- | ------ | --------- | ---------------- |
| 1         | Carlos | Rodríguez | Carlos Rodríguez |
| 2         | María  | González  | María González   |
| 3         | José   | Martínez  | José Martínez    |
| 4         | Ana    | Fernández | Ana Fernández    |
| 5         | Luis   | Pérez     | Luis Pérez       |


### 2 - Generate a new table by selecting specific colums

```
Tabla cliente 2 = SELECTCOLUMNS(dim_clientes, "nombre",dim_clientes[Nombre], "correo", dim_clientes[Email])
```
| Nombre           | Correo                      |
| ---------------- | --------------------------- |
| Carlos | carlos.rodriguez\@email.com |
| María   | maria.gonzalez\@email.com   |
| José    | jose.martinez\@email.com    |
| Ana    | ana.fernandez\@email.com    |
| Luis       | luis.perez\@email.com       |

### 3 - Generate a table with records greater than 15 (FILTERING)
```
Tabla Ventas > 15 = FILTER(fact_ventas, fact_ventas[Subtotal] > 15)
```
