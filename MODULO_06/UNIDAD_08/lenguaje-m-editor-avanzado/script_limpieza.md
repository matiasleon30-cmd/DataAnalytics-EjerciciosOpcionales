# Script de limpieza de ventas - TechStore

let
  // Paso 1: Fuente de datos original ingresada manualmente.
  Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("XZBBTsMwEEWvMvK6QbYTQ1gmtBIIKlU0iEXahet6YSnJRE4scZ2egSPkYrg2lTC7saX35s9vW8LIihwIvMlxxhF2FoEJOBD/+4T96GapzPI9+CfjlN5R6idOeZFRllFBjquW8GDYops0vAyyWy79yRqFQSKV0hNag9MVLP8JyiDIY4RGq06eEbZaLZfhJti9f2zqyg+PIoUZD3Dxu30wM1ooXmN2lWYvRBKdZzQPsIibK+fzuk5aPUHdBEHlzgbj1SnJaCDvA7nfr2HzNWs7+NqaGtLELE/Y/FbYQ2A/9UnJHp7Xcd/fnkqRctdTjz8=", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [id_venta = _t, nombre_producto = _t, categoria = _t, precio = _t, fecha_venta = _t]),
    
    // Paso 2: Eliminar espacios al inicio y al final del nombre del producto.
    LimpiarEspacios = Table.TransformColumns(
        Origen,
        {{"nombre_producto", Text.Trim, type text}}
    ),

    // Paso 3: Estandarizar las categorías para evitar clasificaciones inconsistentes.
    EstandarizarCategoria = Table.TransformColumns(
        LimpiarEspacios,
        {{"categoria", Text.Proper, type text}}
    ),

     // Paso 4: Excluir registros de prueba para evitar distorsiones en el análisis.
    EliminarPruebas = Table.SelectRows(
        EstandarizarCategoria,
        each [categoria] <> "Prueba"
    ),

    // Paso 5: Asignar tipos de datos correctos para facilitar el análisis.
    TiparColumnas = Table.TransformColumnTypes(
        EliminarPruebas,
        {
            {"id_venta", Int64.Type},
            {"nombre_producto", type text},
            {"categoria", type text},
            {"precio", type number},
            {"fecha_venta", type date}
        },
        "en-US"
    )
in
    TiparColumnas