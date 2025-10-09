# Tests de funcionamiento (pruebas unitarias)

## Endpoint de creacion de preguntas

| Input | Output | Contexto |
|-------|--------|----------|
| "texto": "¿Cuál es la capital de Chile?", "materia":, "alternativaA": "Santiago", "alternativaB": "Buenos Aires", "alternativaC": "Lima", "alternativaD": "La Paz", "correcta": "A", "libre": false | Código 400, Bad Request. | Fallo a la hora de crear pregunta, esto por falta de materia. |
| "texto": "¿Cuál es la capital de Chile?", "materia": "HCS", "alternativaA": "Santiago", "alternativaB": "Buenos Aires", "alternativaC": "Lima", "alternativaD": "La Paz", "correcta": "A", "libre": false | Código 200, OK. | Exito a la hora de crear pregunta. |

## Endpoint de ?
| Input | Output | Contexto |
|-------|--------|----------|
| | | |
| | | |