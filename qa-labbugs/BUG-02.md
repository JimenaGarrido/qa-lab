# BUG-02: POST /booking acepta una fecha de salida anterior a la de entrada y crea la reserva con código 200

| Campo | Detalle |
|---|---|
| **Entorno** | Restful-Booker (https://restful-booker.herokuapp.com), API pública de práctica. Postman, colección qa-lab |
| **Fecha** | 2026-12-18 |
| **Severidad** | Alta |
| **Caso de prueba** | CN-10 (ver `casos-negativos-crear-reserva.md`) |

**Por qué es Alta:** el sistema guarda reservas cuya fecha de salida es anterior a la de entrada. No se puede saber cuántos días dura la estancia ni calcular el cobro: con estos datos, la estancia calculada sería de −2 noches.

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
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": { "checkin": "2026-12-22", "checkout": "2026-12-20" },
  "additionalneeds": "Breakfast"
}
```

## Resultado esperado

La API rechaza la petición con `400 Bad Request` y un mensaje que indique que la fecha de salida debe ser posterior a la de entrada. No se crea la reserva.

## Resultado actual

La API responde `200 OK` y crea la reserva (`bookingid` 4968) con `"checkin": "2026-12-22"` y `"checkout": "2026-12-20"`.

## Evidencia

`evidencia/bug-02.png`: captura de Postman con el Body enviado y la respuesta.

## Notas

- La API no publica reglas de validación. Se asume que la fecha de salida no puede ser anterior a la fecha de entrada.
- Pendiente: probar el valor frontera `checkin` = `checkout` (mismo día).
