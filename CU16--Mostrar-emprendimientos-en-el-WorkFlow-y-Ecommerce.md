# Identificación

| Campo               | Información                                                                                                           |
|---------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Autor**           | @Juan - 12/09/2024                                                                                                    |
| **Nombre**          | Mostrar emprendimientos en el WorkFlow y Ecommerce                                                                    |
| **Descripción**     | El administrador podrá ver dos opciones para ver los emprendimientos registrados: los emprendimientos activos en el proceso de WorkFlow y los que se encuentran en el Ecommerce. |
| **Datos entrada**   | N/A                                                                                                                   |
| **Datos salida**    | Botón para ver los emprendimientos registrados en el Ecommerce y otro para los que se encuentran en el WorkFlow.      |
| **Actor**           | Administrador                                                                                                        |
| **Requerimiento base** | RQ-15                                                                                                              |
| **Precondiciones**  | El Actor debe estar registrado en el sistema y haber iniciado sesión.<br>Deben existir emprendimientos registrados.<br>El Actor debe haber ingresado al apartado de emprendimientos. |
| **Postcondiciones** | Botones para ver la información.                                                                                      |
| **Mockup**          | N/A                                                                                                                   |

# Flujo

| Actor     | Sistema                                |
|-----------|----------------------------------------|
| 1. El administrador accede a su cuenta (Inicia sesión). |                                        |
| 2. El administrador se dirige al apartado de emprendimientos. |                                        |
| 3. El sistema le mostrará 2 botones: uno para los emprendimientos en Ecommerce y otro para los emprendimientos que están en el WorkFlow. |                                        |

# Excepciones

| Paso                                                   | Solución                                                      |
|--------------------------------------------------------|---------------------------------------------------------------|
| 3. No se encuentran registrados ningún emprendimiento. | 3.1 El sistema mostrará el mensaje "No se han encontrado emprendimientos registrados". |
