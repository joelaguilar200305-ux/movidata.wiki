## Pruebas y verificaciones documentadas

- HU-05: tres pruebas unitarias del `DataLoader`; la evidencia reporta que pasaron.
- HU-07: prueba de inserción simulada con colección `Mock`.
- HU-08: validaciones de filtros y combinaciones, con evidencia en terminal.
- HU-10: consultas de rutas y orígenes validadas.
- HU-11: validación de resultados de recaudación.
- SCRUM-34: pruebas para demanda, perfiles, top de destinos y fábrica de estrategias; todas aparecen como correctas en el informe.
- SCRUM-29: comprobación de que `DataLoadError`, `RepositoryError` y `AnalysisError` heredan de `AppError`.
- HU-05: validación de calidad en MongoDB para un millón de documentos.

**Comando único para ejecutar la suite completa:** 

## Resultados de calidad reportados

En el subconjunto de un millón de documentos de MongoDB, el informe de ingesta reporta cero campos vacíos en los campos revisados, cero identificadores duplicados, cero horas fuera de rango y cero fechas con formato inválido. También señala que el campo `hour` estaba almacenado como texto en los 1,000,000 de documentos, aunque debería ser numérico. La corrección de ese tipo queda por confirmar.

## Registro de eventos

`utils/logging_config.py` define `get_logger()` para enviar mensajes a consola y a `logs/movidata.log`. Los niveles documentados son DEBUG, INFO, WARNING y ERROR. La carpeta `logs/` se excluye mediante `.gitignore`.
