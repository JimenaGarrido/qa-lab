# BUG-01: POST /booking acepta un totalprice negativo y crea la reserva con código 200

| Campo | Detalle |
|---|---|
| **Entorno** | Restful-Booker (https://restful-booker.herokuapp.com), API pública de práctica. Postman, colección qa-lab |
| **Fecha** | 2026-12-18 |
| **Severidad** | Alta |
| **Caso de prueba** | CN-01 (ver `casos-negativos-crear-reserva.md`) |

**Por qué es Alta:** el sistema guarda reservas con precio negativo sin avisar. Cualquier cálculo de cobro, factura o reporte de ingresos que use ese dato saldría mal, y nadie se daría cuenta hasta que el daño ya esté hecho.

**Precondiciones:** ninguna. Crear una reserva no requiere token.

## Pasos para reproducir

1. Enviar una petición `POST` a `https://restful-booker.herokuapp.com/booking`.
2. Agregar el header `Accept: application/json`.
3. En el Body (raw, JSON), enviar los datos de prueba.
4. Revisar el código de estado y el Body de la respuesta.

## Datos de prueba

```json
{
  "firstname": "Ana",
  "lastname": "Prueba",
  "totalprice": -50,
  "depositpaid": true,
  "bookingdates": { "checkin": "2026-12-20", "checkout": "2026-12-22" },
  "additionalneeds": "Breakfast"
}
```

## Resultado esperado

La API rechaza la petición con `400 Bad Request` y un mensaje que indique que el precio no puede ser negativo. No se crea la reserva.

## Resultado actual

La API responde `200 OK` y crea la reserva (`bookingid` 3080) con `"totalprice": -50`.

## Evidencia

`evidencia/bug-01.png`: captura de Postman con el Body enviado y la respuesta.

## Notas

- La API no publica reglas de validación. Se asume que el precio debe ser mayor que 0.
- El mismo comportamiento se observa con `totalprice: 0` (CN-09).
