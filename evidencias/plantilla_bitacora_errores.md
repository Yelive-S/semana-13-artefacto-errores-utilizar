# Bitacora tecnica de errores

## Datos del estudiante

Nombre: Mallerli Quintana, Doralba Franco, Yesica Velez
Grupo: manana
Fecha: 2026-06-09
Entorno utilizado: Visual Studio Code y Python
Sistema operativo: Windows

## Registro de errores corregidos

| No. | Error encontrado | Mensaje mostrado por Python | Linea o bloque | Causa identificada | Solucion aplicada | Como verifique que funciono |
|---:|---|---|---|---|---|---|
| 1 | Nombre incorrecto del archivo CSV | `FileNotFoundError: [Errno 2] No such file or directory: '...produccion.csv'` | BLOQUE 1 - `DATA_FILE` | El codigo buscaba `produccion.csv`, pero el archivo real se llama `produccion_rural.csv`. | Se cambio la ruta a `produccion_rural.csv`. | El script pudo abrir el archivo CSV sin error. |
| 2 | Nombre incorrecto de la carpeta de salida | `FileNotFoundError: [Errno 2] No such file or directory: '...outputs/reporte_rural.txt'` | BLOQUE 1 - `OUTPUT_FILE` | El codigo usaba la carpeta `outputs`, pero la carpeta correcta del proyecto es `output`. | Se cambio la ruta de salida a `output/reporte_rural.txt`. | El reporte se genero en la carpeta correcta. |
| 3 | Variable incorrecta en el retorno de `leer_csv` | `UnboundLocalError` o `NameError` por variable no definida | BLOQUE 2 - funcion `leer_csv` | La lista de filas se guardaba en `filas`, pero se intentaba retornar otra variable. | Se cambio el retorno a `return filas`. | La funcion retorno correctamente la lista de diccionarios del CSV. |
| 4 | Conversion numerica sin manejo de errores | `ValueError: could not convert string to float` | BLOQUE 3 - funcion `convertir_a_numero` | Algunos registros podian tener valores vacios o invalidos en campos numericos. | Se agrego `try/except` para retornar `None` cuando el valor no se puede convertir. | Los registros invalidos se detectaron sin detener el programa. |
| 5 | Formato de fecha incorrecto | `ValueError: time data '2026-02-23' does not match format` | BLOQUE 4 - funcion `fecha_valida` | El CSV usa fechas en formato `YYYY-MM-DD`, pero el codigo validaba otro formato. | Se cambio el formato a `"%Y-%m-%d"`. | Las fechas validas del CSV fueron aceptadas correctamente. |
| 6 | Nombre de columna mal escrito | `KeyError: 'cantida'` | BLOQUE 5 - funcion `limpiar_registros` | El codigo intentaba leer la columna `cantida`, pero la columna correcta es `cantidad`. | Se corrigio a `registro["cantidad"]`. | La cantidad se pudo leer sin errores. |
| 7 | Validacion incorrecta de cantidad negativa | Registros invalidos aparecian como validos | BLOQUE 5 - funcion `limpiar_registros` | Las cantidades negativas no se estaban enviando correctamente a la lista de invalidos. | Se agregaron los registros con cantidad negativa a `invalidos`. | El programa detecto 5 registros invalidos. |
| 8 | Acumulacion incorrecta por producto | El reporte no sumaba correctamente la cantidad total | BLOQUE 6 - funcion `analizar_por_producto` | Se reemplazaba el total en vez de acumularlo. | Se uso `+=` para sumar cantidades e ingresos. | Los productos mostraron cantidades e ingresos totales positivos. |
| 9 | Variable no definida al calcular finca mayor | `NameError: name 'finca_mas_alta' is not defined` | BLOQUE 7 - funcion `calcular_finca_mayor_ingreso` | El retorno usaba un nombre de variable diferente al que se habia creado. | Se retorno `finca_mayor` junto con su ingreso. | La funcion identifico la finca con mayor ingreso estimado. |
| 10 | Carpeta de salida no creada antes de escribir | `FileNotFoundError` al generar el reporte | BLOQUE 8 - funcion `generar_reporte` | El codigo intentaba escribir el archivo sin asegurar que existiera la carpeta `output`. | Se agrego `OUTPUT_FILE.parent.mkdir(parents=True, exist_ok=True)`. | El archivo `output/reporte_rural.txt` se genero correctamente. |
| 11 | Nombre incorrecto de funcion en `main` | `NameError: name 'analizar_productos' is not defined` | BLOQUE 9 - funcion `main` | Se llamaba una funcion que no existia con ese nombre. | Se corrigio la llamada a `analizar_por_producto(validos)`. | El programa completo se ejecuto sin errores y genero el reporte final. |

## Reflexion tecnica

1. Cual fue el error mas dificil de corregir?

El error mas dificil fue el de la validacion de cantidades negativas, porque no siempre genera un mensaje de error en la terminal. El programa podia ejecutarse, pero clasificar mal los datos. Para detectarlo fue necesario revisar la logica y comprobar el resultado del reporte.

2. Que aprendiste sobre lectura de errores en la terminal?

Aprendi que los mensajes de Python ayudan a encontrar el problema porque indican el tipo de error, el archivo y la linea donde ocurre. Por ejemplo, `FileNotFoundError` ayuda a identificar rutas incorrectas, `KeyError` muestra columnas mal escritas y `NameError` indica variables o funciones inexistentes.

3. Por que es importante probar despues de cada cambio?

Es importante porque permite confirmar si la correccion funciono antes de seguir modificando el codigo. Si se cambian muchas cosas al mismo tiempo, despues es mas dificil saber cual cambio soluciono el problema o cual genero un error nuevo.

4. Que ventaja tiene organizar el proyecto en carpetas?

La organizacion en carpetas facilita encontrar los datos, el codigo, los reportes, los documentos y las evidencias. Tambien hace que el proyecto sea mas claro para revisar, ejecutar y entregar.
