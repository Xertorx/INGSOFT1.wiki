## Identificación

| Campo            | Información                                                                 |
|------------------|-----------------------------------------------------------------------------|
| **Autor**        | @Juan- 12/09/2024                                                       |
| **Nombre**       | Solicitar deshabilitación de perfil comercial                               |
| **Descripción**  | El emprendedor podrá solicitar la deshabilitación de su perfil comercial, mediante el botón "Deshabilitar Cuenta" dentro de "Opciones de Usuario". Deberá proporcionar una justificación. |
| **Datos entrada**| Justificación del emprendedor                                               |
| **Datos salida** | "Confirmación de solicitud enviada. Estado de perfil: Deshabilitado"         |
| **Actor**        | Emprendedor                                                                 |
| **Requerimiento base** | RQ-012                                                                |
| **Precondiciones**| "El Actor debe estar registrado en el sistema y haber iniciado sesión. El perfil comercial debe estar en estado Activo." |
| **Postcondiciones**| El perfil comercial queda deshabilitado.                                   |
| **Mockup**       | N/A                                                                         |

## Flujo

| Actor            | Sistema                                                                     |
|------------------|-----------------------------------------------------------------------------|
| 1. El emprendedor accede a su perfil. | |
| 2. Selecciona la opción "Deshabilitar perfil". | |
|         |3. Ingresa una justificación. |
| |  4. El sistema registra la solicitud.|

## Excepciones

| Paso  | Solución  |
|-------|-----------|
|   4. El sistema no logra registrar la solicitud    | 4.1 El sistema mostrara un mensaje de que no es posible registrar la solcitud          |
