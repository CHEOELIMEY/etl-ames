# 7. Validación de salida.csv

## 7.1. Estrategia de validación

La validación del archivo final se realizó mediante Python y Pandas en Google Colab, utilizando el notebook de autovalidación suministrado para el proyecto.

El propósito fue comprobar que la salida generada cumpliera las dimensiones, estructura, integridad y reglas de transformación establecidas en el enunciado.

La validación permitió identificar inconsistencias durante el desarrollo y realizar ajustes en Azure Data Factory antes de generar la versión definitiva.

## 7.2. Validación estructural

| Indicador | Resultado observado | Estado |
|---|---:|---|
| Registros | 2930 | Aprobado |
| Columnas | 81 | Aprobado |
| PID únicos | 2930 | Aprobado |
| PID duplicados | 0 | Aprobado |
| PID faltantes | 0 | Aprobado |
| PID adicionales | 0 | Aprobado |
| Valores nulos según el validador | 0 | Aprobado |
| Orden de columnas | Correcto | Aprobado |

Los resultados demuestran que el archivo final conserva el universo original de propiedades y presenta la estructura requerida.

## 7.3. Convención de encabezados

Se adoptó la convención camelCase para los nombres de las columnas, respetando las siglas y excepciones definidas por el esquema requerido.

Inicialmente, algunos encabezados se encontraban en formato PascalCase, lo que generó inconsistencias durante la validación.

Para solucionar este problema, se ajustó la transformación ColumnasFinales en Azure Data Factory.

Después de la corrección, las tres pruebas correspondientes a nombres de columnas fueron aprobadas.

## 7.4. Resultados de la autovalidación

| Criterio | Pruebas | Errores | Estado |
|---|---:|---:|---|
| Dimensiones correctas | 4 | 0 | Aprobado |
| Ausencia de nulos | 3 | 0 | Aprobado |
| Nombres de columnas | 3 | 0 | Aprobado |
| Transformaciones obligatorias | 5 | 0 | Aprobado |
| Transformaciones opcionales | 4 | 0 | Aprobado |
| Variables de calidad | 1 | 0 | Aprobado |
| Extracción de MongoDB | 8 | 0 | Aprobado |
| **Total** | **28** | **0** | **Aprobado** |

El porcentaje de cumplimiento de las pruebas ejecutadas fue del 100 %.

![Figura 6. Resultados de la autovalidación](../evidencias/04_Validacion_Final_Ames.png)

**Figura 6.** Resumen de resultados del notebook de autovalidación, documentado el 28 de noviembre de 2026.

## 7.5. Errores identificados y correcciones

| Hallazgo | Acción correctiva |
|---|---|
| Encabezados incompatibles | Estandarización mediante camelCase |
| Valores numéricos faltantes | Aplicación de reglas de tratamiento de ausencias |
| Valores categóricos faltantes | Incorporación de marcadores según el tipo de variable |
| Códigos numéricos de calidad | Conversión a las abreviaturas requeridas |
| Espacios adicionales en variables de venta | Limpieza de cadenas de texto |

Los ajustes fueron realizados en Azure Data Factory y posteriormente se generó una nueva versión del archivo final.

La última validación permitió comprobar que las inconsistencias detectadas habían sido corregidas según las pruebas del notebook.

## 7.6. Verificación de la ejecución

La última ejecución documentada de la canalización PL_ProyectoFinal_Ames presentó los siguientes resultados:

- Actividades ejecutadas: 8.
- Actividades exitosas: 8.
- Actividades fallidas: 0.

![Figura 7. Ejecución final del pipeline](../evidencias/03_Ejecucion_Exitosa_Ames.png)

**Figura 7.** Resultado del monitoreo de la ejecución en Azure Data Factory.

El éxito de la ejecución técnica fue complementado con la validación del contenido del archivo generado.

## 7.7. Interpretación de los resultados

La aprobación de las 28 pruebas permite establecer que la salida cumple los criterios evaluados por el notebook.

La comparación de los identificadores PID con la fuente principal confirma que no se perdieron ni duplicaron propiedades en el resultado consolidado.

Asimismo, las pruebas correspondientes a transformaciones obligatorias, opcionales, variables de calidad y extracción de MongoDB respaldan la consistencia de las reglas implementadas.

El resultado de la autovalidación no constituye la calificación definitiva del proyecto ni reemplaza la evaluación académica del docente.

## 7.8. Evidencias de validación

- [Archivo final salida.csv](../../out/salida.csv)
- [Notebook de validación y exploración](../../notebooks/validar_salida_ames.ipynb)
- [Captura de resultados](../evidencias/04_Validacion_Final_Ames.png)
- [Ejecución exitosa del pipeline](../evidencias/03_Ejecucion_Exitosa_Ames.png)

El notebook incluye las comprobaciones finales y las exploraciones complementarias de las fuentes originales.

---

[Volver al índice](../../report.md)
