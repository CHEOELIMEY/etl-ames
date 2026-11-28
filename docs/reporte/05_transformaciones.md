# 5. Transformaciones realizadas

## 5.1. Cálculo del área habitable

El área habitable de cada propiedad se obtuvo mediante la suma de las áreas correspondientes al primer piso, segundo piso y áreas terminadas de baja calidad.

La regla implementada corresponde a:

grLivArea = firstFlrSF + secondFlrSF + lowQualFinSF

Esta transformación permite consolidar las áreas individuales en una variable que representa el espacio habitable sobre el nivel del suelo.

La operación fue incorporada al flujo de datos de Azure Data Factory y su resultado fue evaluado mediante el notebook de autovalidación.

## 5.2. Agregación de habitaciones y baños

La tabla FloorDetail presenta una relación de uno a muchos respecto a PID.

Para evitar la multiplicación de propiedades, se implementó la transformación AgruparFloorDetail antes de realizar la unión con la fuente principal.

Se utilizaron funciones de suma para consolidar:

- Habitaciones.
- Baños completos.
- Medios baños.

| Indicador | Resultado |
|---|---:|
| Registros originales | 4182 |
| PID únicos | 2930 |
| Registros adicionales por PID | 1252 |
| Registros esperados después de agrupar | 2930 |

Esta transformación permite obtener los totales correspondientes a cada propiedad, independientemente del número de pisos registrados.

## 5.3. Transformación de la fecha de venta

La tabla SaleProperty contiene la fecha de venta de cada propiedad.

A partir de esta fecha se derivaron dos variables:

| Variable de salida | Regla |
|---|---|
| moSold | Extraer el mes de la fecha de venta |
| yrSold | Extraer el año de la fecha de venta |

La separación de estos componentes facilita posteriores análisis temporales de las transacciones inmobiliarias.

## 5.4. Tratamiento del año de remodelación

Durante la exploración de AmesProperty.csv se identificaron 1569 valores faltantes en Year Remod/Add.

Se estableció la siguiente regla:

- Cuando el año de remodelación está presente, se conserva su valor original.
- Cuando está ausente, se utiliza el año de construcción de la propiedad.

Esta transformación permite completar la variable sin asignar fechas arbitrarias y cumple la regla de negocio establecida en el proyecto.

## 5.5. Estandarización de variables de calidad

Se utilizó la correspondencia definida en el catálogo typequality para interpretar los códigos numéricos de calidad.

| Código | Abreviatura | Descripción |
|---:|---|---|
| 1 | Ex | Excelente |
| 2 | Gd | Bueno |
| 3 | TA | Promedio |
| 4 | Fa | Regular |
| 5 | Po | Deficiente |

La conversión se implementó mediante reglas condicionales en el flujo de datos.

Los valores que ya se encontraban expresados mediante las abreviaturas correspondientes fueron conservados.

Esta decisión permitió unificar las representaciones de calidad procedentes de las diferentes fuentes.

## 5.6. Tratamiento de datos ausentes de MongoDB

Las colecciones documentales presentan una cobertura diferente respecto al universo de propiedades.

| Colección | Documentos | Propiedades sin documento |
|---|---:|---:|
| Garage | 2773 | 157 |
| Pool | 13 | 2917 |
| Bsmt | 2851 | 79 |
| Misc | 106 | 2824 |

Después de realizar las uniones LEFT JOIN, se aplicaron las siguientes reglas:

- Variables cualitativas ausentes: NA.
- Variables numéricas ausentes: 0.

Por ejemplo, una propiedad sin registro de piscina recibe NA en la variable correspondiente a su calidad y 0 en el área.

Las reglas también contemplan valores faltantes dentro de documentos existentes.

Un cero registrado originalmente se conserva como valor válido. Sin embargo, el archivo final no incluye un indicador adicional que permita distinguir todos los ceros originales de los asignados durante la transformación.

## 5.7. Transformaciones opcionales

Se decidió conservar los valores originales de las siguientes variables:

- Neighborhood.
- Condition 1.
- Condition 2.
- Lot Shape.

Esta decisión evita conversiones innecesarias y conserva el significado original de las categorías.

La estrategia adoptada obtuvo un resultado aprobado en las cuatro pruebas correspondientes a las transformaciones opcionales.

## 5.8. Correcciones adicionales de calidad

Durante la validación inicial se identificaron inconsistencias relacionadas con valores faltantes, encabezados y representaciones de calidad.

Se incorporaron ajustes mediante las transformaciones ColumnasFinales y CorreccionFinal.

Entre las principales correcciones se encuentran:

| Variable o componente | Corrección |
|---|---|
| lotFrontage | Tratamiento de 490 valores faltantes |
| masVnrArea | Tratamiento de 23 valores faltantes |
| masVnrType | Tratamiento de 23 valores faltantes |
| electrical | Tratamiento de un valor faltante |
| saleType | Eliminación de espacios innecesarios |
| saleCondition | Eliminación de espacios innecesarios |
| Encabezados | Estandarización mediante camelCase |
| Variables de calidad | Conversión de códigos a abreviaturas |

Estas correcciones permitieron mejorar la consistencia del archivo consolidado y superar las inconsistencias detectadas durante las primeras validaciones.

## 5.9. Matriz de transformaciones

| Transformación | Fuente | Operación | Validación |
|---|---|---|---|
| Área habitable | AmesDBTemp | Suma de áreas | Aprobada |
| Habitaciones y baños | FloorDetail | Agrupación y suma por PID | Aprobada |
| Mes y año de venta | SaleProperty | Extracción de componentes de fecha | Aprobada |
| Año de remodelación | AmesProperty | Sustitución condicional | Aprobada |
| Variables de calidad | Catálogo typequality | Conversión de códigos | Aprobada |
| Ausencias documentales | MongoDB | Asignación de NA y 0 | Aprobada |
| Variables opcionales | AmesProperty | Conservación de valores originales | Aprobada |
| Encabezados | Fuentes integradas | Estandarización camelCase | Aprobada |

## 5.10. Resultados de validación

| Criterio | Pruebas | Errores | Estado |
|---|---:|---:|---|
| Transformaciones obligatorias | 5 | 0 | Aprobado |
| Transformaciones opcionales | 4 | 0 | Aprobado |
| Variables de calidad | 1 | 0 | Aprobado |
| Extracción de MongoDB | 8 | 0 | Aprobado |

![Figura 2. Validación de las transformaciones](../evidencias/04_Validacion_Final_Ames.png)

**Figura 2.** Resultados del notebook de autovalidación del proyecto Ames.

Los resultados respaldan el cumplimiento de las reglas evaluadas por el notebook y evidencian la importancia de validar las transformaciones antes de considerar terminada una solución ETL.

## 5.11. Evidencias y limitaciones

- [Flujo de datos implementado](../evidencias/02_Flujo_Datos_Ames.png)
- [Plantilla ARM del proyecto](../../pipelines/ARMTemplateForFactory.json)
- [Notebook de validación](../../notebooks/validar_salida_ames.ipynb)

Las fórmulas descritas representan las reglas de negocio implementadas. El detalle técnico de las expresiones se encuentra en los artefactos de Azure Data Factory.

No se incorporaron capturas individuales de todas las expresiones ni mediciones independientes de cada etapa intermedia.

---

[Volver al índice](../../report.md)
