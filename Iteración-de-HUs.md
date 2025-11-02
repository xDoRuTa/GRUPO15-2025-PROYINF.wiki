_**HU9 : Asignación de preguntas.**_

	* Se puede asignar una pregunta como libre, la prueba fue exitosa.

_**HU10 : Resolución preguntas libres.**_

	* Permite obtener una de las preguntas asignadas como libres.

	* No retorna una respuesta correcta, ni un feedback de momento.

	Trade-off:
		
		* Implementar guardado de respuestas.
		* Implementar exhibición de alternativas.
		* Implementar retorno de feedback.

	Riesgos asociados:

		* Un aumento en la cantidad de código.
		* Un cambio drástico en el código

	Rationale:

		*  Mejor experiencia de usuario (del alumno más bien).
                *  Más rapidez en el aprendizaje del alumno


_**HU 12: Conexión con Classroom**_

	*  Permite al administrador conectar un curso de classroom a la página.

	*  No permite la conexión de alumnos, solo docentes.

	*  No existe un frontend claro (solo muestra el JSON del curso en cuestión)

	Trade-off:

		* Implementar el sistema de reconocimiento de alumnos.
		* Creación de un frontend claro de los cursos.

	Riesgos:

		* Un aumento en la cantidad de código.

	Rationale:
	
		* Mejor organización del sistema de asignación.
                * Más flexibilidad a la hora de asignar ensayos a un curso.
                * Sistema más sólido gracias al respaldo de Classroom.