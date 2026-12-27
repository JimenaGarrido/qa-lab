# qa-lab

Laboratorio de pruebas de software de Jimena Garrido, Ingeniera en Informática (IPN UPIICSA).

## Etapa A: pruebas de API REST con Postman

Pruebas de [Restful-Booker](https://restful-booker.herokuapp.com), una API pública de reservas de hotel hecha para practicar pruebas.

### Qué hay aquí

| Archivo | Contenido |
|---|---|
| `postman/` | Colección y entorno de Postman, listos para importar |
| `casos-negativos-crear-reserva.md` | 11 casos negativos y de frontera para `POST /booking`, con lo esperado y lo obtenido |
| `bugs/` | Reportes de defectos con pasos para reproducir, severidad y evidencia |
| `evidencia/` | Capturas de Postman |

### La colección

Cubre el ciclo completo de una reserva: **crear → consultar → pedir token → actualizar → borrar**, encadenado sin copiar datos a mano.

- **Variables de entorno:** `baseUrl`, y `token` y `bookingid`, que se guardan solos con scripts *After response*.
- **Pruebas automáticas (`pm.test`)** en 5 peticiones: código de estado, campos del cuerpo, tipo de dato y tiempo de respuesta.
- **Resultado:** la colección corre completa en verde en el Collection Runner (8 de 8 pruebas).

### Hallazgos

Diseñé 11 casos negativos con **partición de equivalencia**, **valores frontera** y **reglas de negocio**. Resultado: **10 fallan y 1 queda como pregunta** para el equipo.

- **Fallas silenciosas:** la API acepta datos inválidos y responde 200. Por ejemplo, precios negativos ([BUG-01](bugs/BUG-01.md)), una fecha de salida anterior a la de entrada ([BUG-02](bugs/BUG-02.md)) y fechas imposibles que se guardan como `0NaN-aN-aN`.
- **Errores del servidor:** responde 500 en lugar de 400 cuando falta un campo obligatorio o llega el tipo equivocado.
- **Respuestas fuera del estándar REST:** `GET /ping` responde 201, crear responde 200 en lugar de 201 y borrar responde 201 "Created".

### Cómo correrla

1. Importa en Postman los dos archivos de `postman/`.
2. Selecciona el entorno `Restful-Booker` (arriba a la derecha).
3. En la colección: **⋯ → Run**.

Las credenciales de `Pedir token` (`admin` / `password123`) son las públicas que publica la API de práctica.

## Siguientes etapas

- Etapa B: los mismos casos automatizados con Python (`requests` + `pytest`).
- Etapa C: pruebas de la API de una tienda propia hecha con Claude Code.
