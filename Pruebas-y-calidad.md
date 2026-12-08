## Pruebas y verificaciones documentadas

- HU-05: tres pruebas unitarias del `DataLoader`; la evidencia reporta que pasaron.
- HU-07: prueba de inserción simulada con colección `Mock`.

***

<img width="887" height="1057" alt="image" src="https://github.com/user-attachments/assets/ec98c128-be73-4e15-813d-3559f9c10538" />

***

- HU-08: validaciones de filtros y combinaciones, con evidencia en terminal.

***
<img width="971" height="872" alt="image" src="https://github.com/user-attachments/assets/52c650e9-94df-4fe2-8421-0df17227e8fa" />

***

- HU-10: consultas de rutas y orígenes validadas.

***
<img width="608" height="483" alt="image" src="https://github.com/user-attachments/assets/011b9e79-f72e-4641-b14a-db6e03731976" />

***

- HU-11: validación de resultados de recaudación.

***
<img width="608" height="326" alt="image" src="https://github.com/user-attachments/assets/65ebb38c-7bbc-4dd2-9983-4c2b85651e91" />

***

- SCRUM-34: pruebas para demanda, perfiles, top de destinos y fábrica de estrategias; todas aparecen como correctas en el informe.
- SCRUM-29: comprobación de que `DataLoadError`, `RepositoryError` y `AnalysisError` heredan de `AppError`.
- HU-05: validación de calidad en MongoDB para un millón de documentos.

**Comando único para ejecutar la suite completa:** 

## Resultados de calidad reportados

En el subconjunto de un millón de documentos de MongoDB, el informe de ingesta reporta cero campos vacíos en los campos revisados, cero identificadores duplicados, cero horas fuera de rango y cero fechas con formato inválido. También señala que el campo `hour` estaba almacenado como texto en los 1,000,000 de documentos, aunque debería ser numérico. La corrección de ese tipo queda por confirmar.

## Registro de eventos

`utils/logging_config.py` define `get_logger()` para enviar mensajes a consola y a `logs/movidata.log`. Los niveles documentados son DEBUG, INFO, WARNING y ERROR. La carpeta `logs/` se excluye mediante `.gitignore`.
