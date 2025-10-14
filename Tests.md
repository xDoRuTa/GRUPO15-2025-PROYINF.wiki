# Tests de funcionamiento (pruebas unitarias)

## Endpoint de creacion de preguntas

| Caso de Prueba | Input | Output | Contexto |
|-------|-------|--------|----------|
|Creación de pregunta sin incluir materia.| "texto": "¿Cuál es la capital de Chile?", "materia":, "alternativaA": "Santiago", "alternativaB": "Buenos Aires", "alternativaC": "Lima", "alternativaD": "La Paz", "correcta": "A", "libre": false | Código 400, Bad Request. | Fallo a la hora de crear pregunta, esto por falta de materia. |
|Creación de pregunta con todos los cuadros necesarios rellenados.| "texto": "¿Cuál es la capital de Chile?", "materia": "HCS", "alternativaA": "Santiago", "alternativaB": "Buenos Aires", "alternativaC": "Lima", "alternativaD": "La Paz", "correcta": "A", "libre": false | Código 201, Creado. | Exito a la hora de crear pregunta. |

### Evidencia:
<img width="1486" height="317" alt="a" src="https://github.com/user-attachments/assets/4c4dc183-0c7a-456a-a115-098a51f44128" />
<img width="1468" height="160" alt="d" src="https://github.com/user-attachments/assets/32f8326a-4790-4710-bf9d-bb37e80b33fa" />
<img width="1470" height="325" alt="b" src="https://github.com/user-attachments/assets/9fa405fa-fe20-411d-ab8f-2f80ec26af6e" />
<img width="1477" height="206" alt="c" src="https://github.com/user-attachments/assets/b1867a34-e99e-4a63-9261-30e69b17d1f2" />


## Endpoint de pregunta libre
| Caso de Prueba | Input | Output | Contexto |
|-------|-------|--------|----------|
|Creación de pregunta libre|{ "texto": "¿Cuánto es 7 por 8?", "materia": "Matemáticas", "alternativaA": "54", "alternativaB": "56", "alternativaC": "62", "alternativaD": "64", "correcta": "B", "libre": true } | Código 201 (Creado). El objeto de respuesta contiene el campo "libre": true. |Se verifica que el sistema procesa correctamente una pregunta cuando el campo libre se establece explícitamente en true. |
| Creación de pregunta marcada como "no libre" |{ "texto": "¿Cuánto es 7 por 8?", "materia": "Matemáticas", "alternativaA": "54", "alternativaB": "56", "alternativaC": "62", "alternativaD": "64", "correcta": "B", "libre": false } |Código 201 (Creado). El objeto de respuesta contiene el campo "libre": false. |Se verifica que el sistema procesa correctamente una pregunta cuando el campo libre se establece explícitamente en false |
|Creación de pregunta sin especificar si es "libre" |{ "texto": "¿Cuánto es 7 por 8?", "materia": "Matemáticas", "alternativaA": "54", "alternativaB": "56", "alternativaC": "62", "alternativaD": "64", "correcta": "B" } | Código 400 (Bad Request). |La prueba, que esperaba un éxito (código 201), reveló que la API devuelve un error porque trata el campo libre como si fuera obligatorio. Este caso de prueba fue exitoso al encontrar un defecto en el comportamiento del sistema. |
### Evidencia:
<img width="1432" height="438" alt="evidencia endpoint 2" src="https://github.com/user-attachments/assets/f8d68a0e-c3d7-4917-81a8-b53c8fdf1e93" />
