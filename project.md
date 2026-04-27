# RASCA - Analiza Factura

## Objetivo

Construir una aplicacion que permita subir una factura en PDF o imagen, extraer sus datos relevantes y generar una salida estructurada lista para revisar, exportar o integrar con otros sistemas.

## Resultado esperado

El sistema deberia ser capaz de:

- recibir facturas en distintos formatos
- extraer texto y campos clave
- identificar errores o datos incompletos
- devolver un resultado estructurado y trazable

## Alcance inicial

Primera version enfocada en:

- carga manual de facturas
- procesamiento de un documento cada vez
- extraccion de proveedor, CIF/NIF, fecha, numero de factura, base imponible, IVA, total y lineas principales
- salida JSON para validacion

## Estructura del proyecto

```text
/
|-- project.md
|-- README.md
|-- .gitignore
|-- docs/
|-- src/
|   |-- ingestion/
|   |-- extraction/
|   |-- validation/
|   `-- export/
|-- tests/
|-- data/
|   |-- samples/
|   `-- output/
`-- scripts/
```

## Propuesta de modulos

### `src/ingestion`

Entrada de archivos, normalizacion de nombres y preparacion del documento para procesado.

### `src/extraction`

OCR, lectura de texto, heuristicas y posterior mapeo a campos estructurados.

### `src/validation`

Reglas de negocio para detectar incoherencias, campos ausentes y formatos invalidos.

### `src/export`

Serializacion de resultados a JSON, CSV u otros formatos futuros.

## Flujo previsto

1. El usuario sube una factura.
2. El sistema detecta el tipo de documento y prepara el input.
3. Se extrae el texto y se localizan campos clave.
4. Se validan los datos.
5. Se genera una salida estructurada y un informe de confianza o errores.

## Entregables de la primera fase

- estructura base del repositorio
- definicion funcional en este documento
- espacio preparado para implementacion, pruebas y muestras

## Siguientes pasos recomendados

1. Elegir stack principal para la primera implementacion.
2. Definir formato exacto del JSON de salida.
3. Anadir facturas de ejemplo anonimizadas en `data/samples/`.
4. Implementar el flujo minimo en `src/`.
5. Crear pruebas con casos reales y casos borde.

## Decisiones pendientes

- stack principal: Python, Node.js o mixto
- proveedor OCR o LLM
- interfaz: CLI, API, web o combinacion
- estrategia de almacenamiento de resultados

## Nota de trabajo

Este repositorio queda preparado para seguir desarrollandose desde Codex en navegador sin depender del equipo local.
