El archivo `viajes_movidata.csv` contiene 16 campos. En el modelo de dominio, los datos del usuario se representan mediante `Tarjeta`; `Viaje` guarda `card_id` para relacionarse con ella.

| Campo | Tipo | Descripción | Ejemplo |
|---|---|---|---|
| `trip_id` | texto | Identificador único del viaje. | `VJE000001847` |
| `card_id` | texto | Identificador de la tarjeta asociada. | `TRJ0045210` |
| `user_type` | texto | Tipo de usuario. | `Estudiante` |
| `district` | texto | Distrito de residencia. | `San Miguelito` |
| `transport_mode` | texto | Modo de transporte. | `Metro` |
| `route_line` | texto | Línea del Metro o ruta de Metrobus. | `Linea 1` |
| `origin` | texto | Estación o parada de origen. | `Albrook` |
| `destination` | texto | Estación o parada de destino. | `San Isidro` |
| `boarding_datetime` | fecha-hora | Fecha y hora del abordaje. | `2024-07-09 08:14:00` |
| `day_of_week` | texto | Día de la semana. | `Tuesday` |
| `hour` | entero | Hora del abordaje, de 0 a 23. | `8` |
| `distance_km` | decimal | Distancia aproximada en kilómetros. | `6.80` |
| `duration_min` | decimal | Duración aproximada en minutos. | `24.3` |
| `fare` | decimal | Tarifa pagada en balboas. | `0.18` |
| `payment_method` | texto | Medio de pago. | `Tarjeta_Metro` |
| `weather` | texto | Clima estimado durante el viaje. | `Lluvia` |

## Entidades

- **Viaje:** contiene los campos propios del recorrido, además de `card_id`.
- **Tarjeta:** contiene `card_id`, `user_type` y `district`.
- **Relación:** una tarjeta puede asociarse con varios viajes.

## Validaciones de ingesta documentadas

El `DataLoader` elimina espacios sobrantes, convierte fechas y valores numéricos, elimina duplicados por `trip_id`, descarta registros inválidos, valida horas entre 0 y 23, modos de transporte y tipos de usuario permitidos, y reporta cuántos registros fueron leídos, cargados y descartados.

***

<img width="612" height="493" alt="image" src="https://github.com/user-attachments/assets/ce6613b8-ee1e-4b87-9781-bdb0774afecc" />

