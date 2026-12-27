# Práctica 2 - Script de limpieza en lenguaje M

**Alumno:** Matias Leon  
**Curso:** Data Analytics - Coderhouse  
**Herramientas:** Power BI Desktop y Power Query

## Objetivo

Desarrollar manualmente un script en lenguaje M para limpiar, 
estandarizar y transformar un conjunto de datos de ventas 
de TechStore utilizando el Editor Avanzado de Power Query.

## Transformaciones realizadas

1. Importación de los datos originales.
2. Eliminación de espacios mediante Text.Trim.
3. Estandarización de categorías mediante Text.Proper.
4. Exclusión de registros de prueba mediante Table.SelectRows.
5. Asignación de tipos mediante Table.TransformColumnTypes.

## Preguntas de análisis

### 1. Si en lugar de Text.Proper hubieras usado Text.Upper,
### ¿qué tendrías que cambiar en el filtro y por qué?

Debería cambiar el valor del filtro de "Prueba" a "PRUEBA",
ya que Text.Upper convierte todos los caracteres a mayúsculas.
Este cambio es necesario porque el lenguaje M es Case
Sensitive y distingue entre mayúsculas y minúsculas.

### 2. Si mañana llega un registro con la categoría "prueba "
### (con un espacio al final), ¿tu script lo elimina?

No. Text.Proper lo convertiría en "Prueba ", pero conservaría
el espacio final. Por lo tanto, no coincidiría exactamente
con "Prueba".

Agregaría una transformación utilizando Text.Trim sobre
la columna categoria, antes de estandarizar las categorías
y aplicar el filtro.
Posteriormente, EstandarizarCategoria debería utilizar
LimpiarCategoria como tabla de entrada.

### 3. ¿Cuál es la diferencia entre Text.Trim y Text.Clean?

Text.Trim elimina los espacios en blanco al principio y al
final de una cadena de texto, sin eliminar los espacios
internos.

Text.Clean elimina caracteres de control, como saltos
de línea y tabulaciones.

Ambas funciones tienen propósitos diferentes y pueden
utilizarse conjuntamente para mejorar la calidad de los
datos de texto.

### 4. ¿Por qué filtraste los registros "PRUEBA" después
### de estandarizar la categoría y no antes?

Porque los registros pueden contener la misma categoría
escrita de diferentes maneras, como "PRUEBA", "prueba"
o "Prueba".

Al estandarizar primero con Text.Proper, todos esos valores
se convierten en "Prueba". Esto permite utilizar una única
condición de filtrado y evita conservar registros de prueba
por diferencias entre mayúsculas y minúsculas.
