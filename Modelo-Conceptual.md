# Modelo Conceptual

![Diagrama en blanco - Diagrama de Clases (1)](https://github.com/user-attachments/assets/5b7be2c8-4a09-43ea-a734-04102b2f4926)

| **Clase**         | **Descripción**                                                                                                                                                                |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Usuario**       | Representa a los usuarios que pueden interactuar con el sistema. Contiene información personal como nombres, apellidos, número de documento, teléfono, estado y contraseña.       |
| **Administrador** | Subclase de Usuario que tiene permisos adicionales para gestionar otros usuarios y el sistema. Contiene atributos específicos como correo electrónico y tipo de documento.        |
| **Emprendimiento**| Representa los emprendimientos registrados en el sistema. Contiene información como nombre del emprendimiento, descripción, categoría, ubicación, fecha de fundación, redes sociales y teléfono. |
| **Planes**        | Representa los planes de consultoría o e-commerce ofrecidos por la plataforma. Contiene información como el nombre del plan, tipo, descripción y precio.                         |
| **WorkFlow**      | Representa el flujo de trabajo asociado a los procesos de consultoría. Incluye las etapas y descripciones del workflow para los emprendimientos.                                  |
| **Factura**       | Representa las facturas generadas por la adquisición de planes. Contiene detalles como el monto, la fecha, el estado de la factura y el método de pago utilizado.                 |
| **Metodo_Pago**   | Define los métodos de pago disponibles para realizar compras o adquirir planes en el sistema, incluyendo el tipo de método y una descripción del mismo.                         |

