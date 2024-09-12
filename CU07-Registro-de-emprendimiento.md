### Registro de emprendimiento
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | @usuario - fecha en formato dd/MM/yyyy |
| Nombre | Registro de Emprendimiento |
| Descripción | El sistema permitirá a los usuarios registrar un emprendimiento nuevo proporcionando la información requerida. |
| Datos salida| Confirmación del registro del emprendimiento.  |
| Actor | Emprendedor|
| Requerimiento  base  | RQ-08|
| Precondiciones  | El usuario debe estar registrado y logueado. |
| Postcondiciones | El emprendimiento queda registrado en el sistema.  |
| Mockup| N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. El emprendedor ingresa los datos del emprendimiento (nombre, NIT, descripción, etc.).	 |  |
| | 2. El sistema valida los datos y registra el emprendimiento. |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Error en los datos ingresados. |2. El sistema muestra un mensaje de error. |