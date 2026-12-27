# Casos negativos y de frontera: Crear reserva (POST /booking)

API: Restful-Booker (https://restful-booker.herokuapp.com), API pública de práctica.
Fecha de ejecución: 2026-12-18. Diseño y ejecución: Jimena Garrido.

Datos válidos de base (cada caso cambia **un solo campo**):

```json
{
  "firstname": "Ana",
  "lastname": "Prueba",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": { "checkin": "2026-12-20", "checkout": "2026-12-22" },
  "additionalneeds": "Breakfast"
}
```

El resultado esperado sale de la convención REST (dato inválido → 400 Bad Request), porque la API no publica reglas de validación. Donde la regla no es obvia, se indica el supuesto.

| ID | Campo | Técnica | Dato enviado | Esperado | Obtenido | Resultado |
|---|---|---|---|---|---|---|
| CN-01 | totalprice | Partición (inválida) | `-50` | 400 | 200, guarda `-50` | ❌ Falla: acepta precio negativo |
| CN-02 | lastname | Tipo de dato | `33` (número) | 400 | **500** Internal Server Error | ❌ Falla: el servidor no maneja el tipo equivocado |
| CN-03 | firstname | Campo vacío | `""` | 400 | 200, guarda el nombre vacío | ❌ Falla: acepta nombre vacío |
| CN-04 | depositpaid | Tipo de dato | `56` | 400 | 200, guarda `true` | ❌ Falla: convierte el número a booleano sin avisar (coerción de tipos) |
| CN-05 | checkout | Partición (inválida) | `2026-12-35` | 400 | 200, guarda `"0NaN-aN-aN"` | ❌ Falla: guarda una fecha corrupta |
| CN-06 | totalprice | Tipo de dato | `""` | 400 | 200, guarda `null` | ❌ Falla: reserva sin precio |
| CN-07 | totalprice | Regla sin confirmar | `1.5` | ? (confirmar si se permiten decimales) | 200, guarda `1` | ⚠️ Pregunta y hallazgo: trunca los decimales sin avisar |
| CN-08 | lastname | Campo faltante | *(sin la llave)* | 400 | **500** Internal Server Error | ❌ Falla: el servidor no maneja un campo obligatorio faltante |
| CN-09 | totalprice | Frontera | `0` | 400 (supuesto: precio > 0) | 200, guarda `0` | ❌ Falla: acepta una reserva gratis |
| CN-10 | checkout | Regla de negocio | checkin `2026-12-22`, checkout `2026-12-20` | 400 | 200, guarda la reserva | ❌ Falla: salida antes de la entrada (−2 noches) |
| CN-11 | lastname | Frontera (longitud) | 1000 caracteres `"A"` | 400 (supuesto: hay un largo máximo) | 200, guarda el texto | ❌ Falla: no valida la longitud |

## Resumen

- 11 casos ejecutados: 10 fallan y 1 queda como pregunta para el equipo.
- **Fallas silenciosas** (acepta o altera datos malos con 200): CN-01, 03, 04, 05, 06, 07, 09, 10, 11.
- **Errores del servidor** (500 en lugar de 400): CN-02 y CN-08.
- Conclusión: la creación de reservas casi no valida los datos de entrada.

## Lecciones de la ejecución

- **Falso positivo evitado en CN-08:** el primer intento dejó `"lastname": ,` (JSON inválido) y la API respondió 400 por el JSON roto, no por el campo faltante. Al corregir el JSON apareció el 500 real.
- **La evidencia tiene que coincidir con el caso:** antes de cada captura se revisa que el Body muestre el dato del caso y que la respuesta tenga un `bookingid` nuevo.
