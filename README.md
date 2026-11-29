# Estudio de Descuentos y Rentabilidad — PontiaSuperStore

Proyecto de análisis de datos y visualización interactiva desarrollado en Python para diagnosticar el impacto de las políticas de descuento sobre los márgenes de beneficio en el dataset **PontiaSuperStore** (9,994 registros, periodo 2014–2017).

## Principales hallazgos

- **Impacto global de los descuentos:** Las operaciones sin descuento generan un beneficio acumulado positivo de **+$320.9k**, mientras que las ventas con algún porcentaje de descuento registran pérdidas netas de **-$34.5k**, erosionando la rentabilidad global del negocio.
- **Concentración regional:** La región **Central** concentra las mayores pérdidas asociadas a políticas de descuento agresivas (~30% promedio).
- **Segmentos y categorías:** Los segmentos **Consumer** y **Corporate** presentan la mayor exposición a márgenes negativos cuando se aplican descuentos elevados en categorías sensibles al precio.

## Estructura del proyecto

```text
entregable_graficos/
├── Pontia-ModuloViz-Entregable-Estudio Descuentos PontiaSuperStore.ipynb   # Notebook principal con código, análisis y visualizaciones
├── Pontia-ModuloViz-Entregable-Estudio Descuentos PontiaSuperStore.html    # Reporte HTML interactivo generado con nbconvert
├── Pontia-ModuloViz-Entregable-Estudio Descuentos PontiaSuperStore_con_codigo.html # Reporte HTML con código y salidas completas
├── regresion_descuentos.html                                               # Gráfico interactivo de regresión descuento vs. beneficio
├── PontiaSuperStore.xls                                                    # Dataset original
├── pyproject.toml                                                          # Configuración y dependencias del proyecto (uv)
├── uv.lock                                                                 # Bloqueo exacto de versiones de paquetes
└── README.md                                                               # Documentación del proyecto

Tecnologías y librerías utilizadas
Lenguaje: Python 3.13

Gestión de entorno y dependencias: uv (pyproject.toml y uv.lock)

Manipulación y limpieza de datos: pandas, openpyxl, python-calamine

Visualización interactiva: plotly (plotly.express, plotly.io)

Exportación y reporting: jupyter, nbformat, nbconvert

Pendiente exportar

