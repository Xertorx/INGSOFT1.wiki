# Identificación

| Campo               | Información                                                                                                           |
|---------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Autor**           | @Juan - 12/09/2024                                                                                                    |
| **Nombre**          | Ver detalles de emprendimientos                                                                                       |
| **Descripción**     | El administrador podrá ver el: Nombre del Emprendimiento, Nombre del Emprendedor, NIT, Categoría, Estado del emprendimiento, etapa, estado en el que se encuentra en el WorkFlow y un botón con la información adicional. La información se mostrará en forma de lista de cada uno de los emprendimientos registrados. |
| **Datos entrada**   | N/A                                                                                                                   |
| **Datos salida**    | Lista de Nombre del Emprendimiento, Nombre del Emprendedor, NIT, Categoría, Estado del emprendimiento, etapa, estado en el que se encuentra en el WorkFlow y un botón con la información adicional. |
| **Actor**           | Administrador                                                                                                        |
| **Requerimiento base** | RQ-14                                                                                                              |
| **Precondiciones**  | El Actor debe estar registrado en el sistema y haber iniciado sesión.<br>Deben existir emprendimientos registrados.   |
| **Postcondiciones** | El sistema mostrará la información enlistada de los emprendimientos.                                                  |
| **Mockup**          | N/A                                                                                                                   |

# Flujo

| Actor     | Sistema                                |
|-----------|----------------------------------------|
| 1. El administrador accede a su cuenta (Inicia sesión). |                                        |
| 2. El administrador se dirige al apartado de emprendimientos. |                                        |
| 3. El sistema le mostrará la información enlistada de los emprendimientos registrados. |                                        |

# Excepciones

| Paso                                                   | Solución                              |
|--------------------------------------------------------|---------------------------------------|
| 3. Error: No se encuentra ningún emprendimiento registrado. | 3.1 Registrar un emprendimiento.       |
