**Alumno:** Matias Leon  
**Curso:** Data Analytics - Coderhouse  
**Herramientas:** Power BI Desktop y Power Query

## 1. Renombrado de columnas

Se renombraron las 20 columnas originales utilizando nombres
descriptivos en español y la convención snake_case.

Por ejemplo:

| Nombre original | Nombre nuevo |
|---|---|
| COD_OP | id_venta |
| COD_CLI | id_cliente |
| NOM_CLI | nombre_cliente |

## 2. Corrección de tipos de datos

Se asignaron los tipos de datos según la naturaleza de
la información almacenada.

## 3. Limpieza de datos

### Valores nulos

Se identificaron los siguientes porcentajes de valores
vacíos durante la inspección de los datos:

Los datos de contacto faltantes se reemplazaron por
"Sin registrar" para conservar las operaciones comerciales.

Los descuentos nulos se conservaron porque no necesariamente
representan descuentos del 0%.

Las ventas sin importe total se excluyeron para evitar
distorsiones en los indicadores comerciales. Esta decisión
reduce la cantidad de operaciones disponibles para el análisis.

### Duplicados

Se eliminaron las filas completamente vacías y los registros
duplicados considerando todas las columnas de la tabla.

El objetivo fue evitar la contabilización repetida de una
misma operación comercial.

## 4. Normalización de la estructura

Se crearon dos consultas mediante la opción Referencia
de Power Query, reutilizando las transformaciones realizadas
en la consulta original.

### Tabla Clientes

Contiene nueve columnas correspondientes a la información
personal y comercial de los clientes.
Se eliminaron los registros duplicados y se verificó la
unicidad de id_cliente.

### Tabla Ventas

Contiene doce columnas correspondientes a las operaciones
comerciales.
Se verificó la ausencia de duplicados y la unicidad de
id_venta.


La separación permite reducir la redundancia de los datos
de clientes y facilita el mantenimiento del modelo.

Ambas tablas conservan id_cliente como campo de vinculación.
