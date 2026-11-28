# 4. Diseño de la integración

## 4.1. Definición del universo de propiedades

Se seleccionó AmesProperty.csv como fuente principal de la integración, debido a que contiene 2930 propiedades con identificadores PID únicos y sin valores nulos.

El objetivo del diseño fue conservar este universo durante todo el proceso ETL, evitando tanto la eliminación como la multiplicación de propiedades.

## 4.2. Estrategia de integración

Se utilizó PID como llave común entre las diferentes fuentes y se implementaron uniones LEFT JOIN en Azure Data Factory.

Esta estrategia permite conservar todos los registros de la fuente principal, incluso cuando no existe información complementaria en alguna de las fuentes secundarias.

## 4.3. Matriz de decisiones de integración

| Fuente secundaria | Cardinalidad original | Preparación previa | Tipo de unión | Llave |
|---|---|---|---|---|
| AmesDBTemp | 1:1 | Extracción y almacenamiento | LEFT JOIN | PID |
| Garage | 1:0..1 | Extracción de MongoDB | LEFT JOIN | PID |
| SaleProperty | 1:1 | Extracción de PostgreSQL | LEFT JOIN | PID |
| FloorDetail | 1:N | Agregación por PID | LEFT JOIN | PID |
| Pool | 1:0..1 | Extracción de MongoDB | LEFT JOIN | PID |
| Bsmt | 1:0..1 | Extracción de MongoDB | LEFT JOIN | PID |
| Misc | 1:0..1 | Extracción de MongoDB | LEFT JOIN | PID |

La cardinalidad de FloorDetail se transforma en una relación 1:1 después de realizar la agregación por PID.

## 4.4. Agregación de FloorDetail

La exploración de los datos originales permitió identificar:

- Registros originales: 4182.
- PID únicos: 2930.
- Registros adicionales por PID: 1252.
- Máximo de registros por propiedad: 2.

Una unión directa con esta tabla habría multiplicado los registros de las propiedades que tienen información correspondiente a dos pisos.

Para evitar este problema, se implementó la transformación `AgruparFloorDetail`, utilizando PID como campo de agrupación y funciones de suma para consolidar las variables correspondientes a habitaciones y baños.

De esta manera, la granularidad esperada después de la agregación es de una fila por propiedad.

## 4.5. Conservación de propiedades sin información complementaria

La exploración de MongoDB permitió identificar las siguientes ausencias de documentos:

| Colección | Propiedades sin documento |
|---|---:|
| Garage | 157 |
| Pool | 2917 |
| Bsmt | 79 |
| Misc | 2824 |

Estas ausencias representan características que no están presentes o registradas en todas las propiedades.

El uso de LEFT JOIN permite conservar estas propiedades y aplicar posteriormente las reglas de tratamiento de faltantes:

- NA para variables cualitativas ausentes.
- 0 para variables numéricas ausentes.

El uso de INNER JOIN habría generado una pérdida de propiedades, especialmente al integrar las colecciones pool y misc.

## 4.6. Arquitectura lógica de integración

```text
CSV + PostgreSQL + MongoDB
            |
            v
    Azure Blob Storage
            |
            v
    DF_Integracion_Ames
            |
            v
 Agregación y uniones por PID
            |
            v
 Transformación y limpieza
            |
            v
 Estandarización de 81 columnas
            |
            v
        salida.csv
            |
            v
Validación con Python y Pandas
```

## 4.7. Evidencia de la integración

![Figura 1. Flujo de integración Ames](../evidencias/02_Flujo_Datos_Ames.png)

**Figura 1.** Flujo de datos implementado en Azure Data Factory. Captura obtenida el 28 de noviembre de 2026.

La figura muestra las fuentes de entrada, la agregación de FloorDetail, las uniones, las transformaciones y la preparación de la salida final.

## 4.8. Verificación de la integridad

| Indicador | Resultado observado |
|---|---:|
| Propiedades originales | 2930 |
| Propiedades en la salida final | 2930 |
| PID duplicados en la salida | 0 |
| PID faltantes respecto a la fuente base | 0 |
| PID adicionales | 0 |

Los resultados finales demuestran que se conservó el universo original de propiedades sin duplicaciones.

La comprobación se realizó mediante el notebook de validación. No se registraron mediciones independientes de cardinalidad después de cada unión, por lo que la verificación documentada corresponde a la salida consolidada.

## Evidencias complementarias

- [Pipeline principal](../evidencias/01_Pipeline_Ames.png)
- [Notebook de validación](../../notebooks/validar_salida_ames.ipynb)
- [Archivo consolidado](../../out/salida.csv)

---

[Volver al índice](../../report.md)
