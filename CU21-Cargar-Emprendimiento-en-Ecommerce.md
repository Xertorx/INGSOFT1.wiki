#Cargar Emprendimiento en Ecommerce
# Identificación

| Campo                | Información                                                                                                                                                          |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Autor**            | "@Juan -12/09/2024"                                                                                                                                                   |
| **Nombre**           | Cargar el emprendimiento a Ecommerce                                                                                                                                  |
| **Descripción**      | El emprendedor tendrá la opción de cargar la información guardada de su emprendimiento mediante un botón en el apartado de su Información de perfil, el cual le permitirá poner visible su emprendimiento en el ecommerce. |
| **Datos entrada**    | N/A                                                                                                                                                                  |
| **Datos salida**     | Tarjeta de Emprendimiento                                                                                                                                             |
| **Actor**            | Emprendedor                                                                                                                                                          |
| **Requerimiento base** | RQ-19                                                                                                                                                               |
| **Precondiciones**   | El usuario debe haber guardado la información solicitada para el emprendimiento.                                                                                      |
| **Postcondiciones**  | Se mostrará la información cargada en el espacio de ecommerce.                                                                                                        |
| **Mockup**           | N/A                                                                                                                                                                  |

## Flujo

| Actor  | Sistema                                                                                                    |
|--------|------------------------------------------------------------------------------------------------------------|
| 1. El actor ingresa a su perfil en el apartado de emprendimiento.                                                    |
| 2. Da click en cargar emprendimiento.                                                                                |
|                                           |3. El sistema cargará la información guardada en el apartado de ecommerce. |

## Excepciones

| Paso | Solución                                                                                                 |
|------|----------------------------------------------------------------------------------------------------------|
| 2. No se encuentra información cargada del emprendimiento | Solicitar al emprendedor cargar información antes de cargar el emprendimiento a ecommerce. |
