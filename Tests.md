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


## Endpoint de ?
| Caso de Prueba | Input | Output | Contexto |
|-------|-------|--------|----------|
| | | | |
| | | | |

### Evidencia: