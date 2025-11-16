## Quality Issue N°1
<img width="583" height="178" alt="image" src="https://github.com/user-attachments/assets/82fd7c56-054a-4139-9233-4e02f3cf494d" />
<img width="981" height="110" alt="image" src="https://github.com/user-attachments/assets/7eae049c-268b-4ef6-97d0-fbee3e228605" />

### Descripción:

Se identificó una oportunidad de mejora en la calidad del código relacionada con el uso de operaciones asíncronas. Actualmente, se utiliza una función async llamada cargarCursos, que es invocada inmediatamente, solo para ejecutar una operación asíncrona. Este patrón introduce código innecesario y reduce la legibilidad y mantenibilidad del código.

En lugar de encapsular la operación asíncrona en una función, se recomienda utilizar directamente top-level await, disponible en entornos modernos de JavaScript. Esto permite escribir código más limpio, directo y fácil de entender, además de evitar posibles problemas de manejo de errores asociados a envoltorios innecesarios.

### Severidad:

Afecta significativamente la mantenibilidad y claridad del código, aunque no implica un fallo funcional inmediato.

### Recomendaciones que consideraremos:

Ninguna, lo dejaremos así para evitar problemas.

## Quality Issue N°2
<img width="641" height="172" alt="image" src="https://github.com/user-attachments/assets/f451b2ff-c19c-45b7-9313-40435b6fc9d1" />
<img width="1114" height="238" alt="image" src="https://github.com/user-attachments/assets/8412bb54-4ec6-480c-9f39-0ada741540ae" />

### Descripción:

El archivo backend/.env contiene el secreto de cliente de Google (GOOGLE_CLIENT_SECRET) escrito de forma directa en el código. Aunque los archivos .env suelen usarse para configuraciones sensibles, si este archivo se incluye en el control de versiones o se expone accidentalmente, el secreto queda comprometido.

Las credenciales de OAuth, como el client secret, deben tratarse como información confidencial y no deben formar parte del código ni de archivos versionados. Su exposición puede permitir que terceros autoricen solicitudes en nombre de la aplicación ante las APIs de Google, lo que representa un riesgo de seguridad.



### Severidad:

Representa una vulnerabilidad crítica que compromete la seguridad del sistema y requiere atención inmediata.

Impacto potencial:

- Acceso no autorizado a datos de usuarios.
- Posibilidad de suplantación de identidad de la aplicación.
- Modificación de datos o ejecución de acciones maliciosas en nombre de los usuarios.
- Violación de políticas de seguridad y posibles consecuencias legales o de confianza.

### Recomendaciones que consideraremos:

"Revoke any leaked secrets and remove them from the application source code. Before revoking the secret, ensure that no other applications or processes are using it. Other usages of the secret will also be impacted when the secret is revoked."
- Se eliminara el token comprometido
- Se eliminara cualquier traza del token en el historial reciente del repositorio.

## Versionamiento

Se uso este código para versionar:
<img width="1402" height="66" alt="image" src="https://github.com/user-attachments/assets/b5fd4d55-e91f-4e28-9f99-d66d1710f5f0" />
