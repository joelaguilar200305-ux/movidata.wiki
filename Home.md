# MoviData Panamá

![Python](https://img.shields.io/badge/Python-3.14-blue) ![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow) ![Tests](https://img.shields.io/badge/pytest-29%20pruebas-brightgreen) ![Version](https://img.shields.io/badge/versi%C3%B3n-1.0-lightgrey)

> Análisis de movilidad urbana del Metro y el Metrobus de Panamá sobre **1,000,000 de viajes**, con Python, MongoDB Atlas, patrones de diseño y un dashboard en Power BI.

| | |
| --- | --- |
| **Institución** | Instituto Técnico Superior Especializado (ITSE) |
| **Asignatura** | Programación 2 (EID 1012) |
| **Profesor** | Joel Guerrero |
| **Repositorio** | https://github.com/joelaguilar200305-ux/movidata |
| **Versión** | 1.0 |
| **Fecha de última revisión** | 11 de diciembre de 2026 |

## Resumen

MoviData Panamá carga viajes del transporte público en MongoDB Atlas, los analiza con Python (demanda, perfiles, rutas y recaudación) y exporta los resultados a archivos CSV y JSON que alimentan un dashboard en Power BI.

```mermaid
flowchart LR
    A[CSV de viajes] --> B[(MongoDB Atlas)]
    B --> C[Repository]
    C --> D[Strategy: 4 análisis]
    D --> E[exports/ CSV y JSON]
    E --> F[Power BI]
```

## Integrantes

| Integrante | Rol |
| --- | --- |
| Yoel Aguilar | Líder técnico: repositorio, estrategias de análisis, exportación y pruebas |
| Rodrigo Sanchez | Arquitectura de datos y dashboard en Power BI |
| Fernando Santamaria | Documentación y BI |
| Pedro Garcia | Ingesta de datos (DataLoader y validaciones), estrategia de demanda (HU-09) y primera versión del servicio de reportes |
| Angel Cardenas | Desarrollador de análisis |

## Índice de la documentación

**Para entender el proyecto**
1. [Descripción del proyecto](Descripción-del-proyecto)
2. [Requisitos y tecnologías](Requisitos-y-tecnologías)
3. [Glosario](Glosario)

**Documentación técnica**
4. [Arquitectura y diseño](Arquitectura-y-diseño)
5. [Patrones de diseño y SOLID](Patrones-de-diseno-y-SOLID)
6. [Diagrama de clases](Diagrama‐de‐clases)
7. [Estructura del proyecto](Estructura-del-proyecto)
8. [Datos y diccionario de datos](Datos-y-diccionario-de-datos)
9. [Flujo de datos](Flujo-de-datos)
10. [Descripción de los análisis](Descripcion-de-los-analisis)
11. [Manejo de excepciones y logging](Manejo-de-excepciones-y-logging)
12. [Dashboard en Power BI](Dashboard-Power-BI) · [Visualización en Power BI](Visualización-en-Power-BI)

**Para usar el sistema**
13. [Instalación y configuración](Instalación-y-configuración)
14. [Manual de usuario](Manual-de-usuario) · [Uso del sistema](Uso-del-sistema)

**Calidad y gestión**
15. [Pruebas y calidad](Pruebas-y-calidad)
16. [Historias de usuario y fases](Historias-de-usuario-y-fases)
17. [Limitaciones conocidas](Limitaciones-conocidas)
18. [Créditos y referencias](Créditos-y-referencias)

## Control de versiones del documento

| Versión | Fecha | Descripción | Autor |
| --- | --- | --- | --- |
| 1.0 | 11/12/2026 | Versión final para la presentación | Equipo MoviData |





