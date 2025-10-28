### Concern 1: Experiencia de usuario fluida durante los ensayos

-   **Atributo de calidad:** Rendimiento (latencia) + Usabilidad.
-   **Impacto en arquitectura:**
    -   Se implementa una arquitectura **SPA (Single Page Application)** con `vite` en el frontend, que se comunica vía API con el backend. Esto evita recargas completas de la página al pasar de una pregunta a otra, haciendo la experiencia más rápida y fluida.
    -   Se requiere que el backend exponga **endpoints de API optimizados** para entregar las preguntas y recibir las respuestas de forma eficiente.
-   **Riesgo:** Si un ensayo es muy extenso, cargar todas las preguntas en una única llamada a la API podría generar una **alta latencia inicial**. Se podría requerir paginación en el futuro.

---

### Concern 2: Gestión segura de roles y permisos

-   **Atributo de calidad:** Seguridad (Autenticación y Autorización) + integración con sistemas de autenticación.
-   **Impacto en arquitectura:**
    -   Se delega la **autenticación** a un servicio externo: **Firebase Authentication**. Esto reduce la complejidad y la superficie de ataque del sistema propio.
    -   Se debe implementar un servicio de **autorización** en el backend que valide el token y el rol del usuario en cada petición a rutas protegidas (ej. creación de preguntas).
-   **Riesgo:** Una **lógica de autorización débil o implementada solo en el frontend** es el principal riesgo de seguridad. Un usuario podría saltarse la interfaz y llamar a la API directamente. Además, existe el riesgo de una **sobrecarga de permisos** difícil de mantener si la aplicación se expande de manera imprevista.

---

### Concern 3: Facilidad para mantener y extender el contenido

-   **Atributo de calidad:** Mantenibilidad + Escalabilidad.
-   **Impacto en arquitectura:**
    -   El uso de **Docker y `docker-compose`**, garantiza consistencia y facilita la incorporación de nuevos desarrolladores y el despliegue a producción.
    -   La elección de **PostgreSQL** permite que el "Banco de Preguntas" crezca de manera ordenada y que se puedan agregar nuevas entidades (como materias o tipos de pregunta) sin reestructuraciones masivas.
-   **Riesgo:** Se identificó la necesidad de reiniciar el servidor para actualizar ensayos. Sugiere una implementación para que los ensayos sean gestionados dinámicamente desde la base de datos.