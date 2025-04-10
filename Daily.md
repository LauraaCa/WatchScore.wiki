## Daily 7
📅 **Fecha:** 08-04-2025 ⏰ **Hora:** 8:00 PM

Registro de Peliculas actores
| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU012 | Laura Castañeda|  Consulte la base de dato de peliculas para realizar el llamado de todo. | Creo un servicio donde liste todas las peliculas creadas y sus atributos.| Probare con un servicio GET para obtener las series.|
| HU002| Juan Velasco |	Inicialice el repositorio para el desarrollo del frontend en Flutter| Desarrollo la interfaz del iniciar sesion de la app| Unire los endpoints con los botones del front|

## Daily 6
📅 **Fecha:** 06-04-2025 ⏰ **Hora:** 4:00 PM

Registro de Peliculas actores
| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU008 | Laura Castañeda|  Valide la creación de series con actores ya creados en la base de datos | Implementé un servicio que permite asociar un actor existente a una serie ya creada.| Realizare pruebas unitarias de la creacion de series con actores.|
| HU013| Juan Velasco |Consulte la base de datos de actores para realizar el llamado de todos. | Implementaré el mapeo de la entidad Actor a su correspondiente DTO para extraer exclusivamente los títulos de las películas y series asociadas."| Probare con un servicio GET para obtener los actores y sus filmes asociados.|


## Daily 5
📅 **Fecha:** 04-04-2025 ⏰ **Hora:** 4:00 PM

Registro de Peliculas actores
| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU008 | Laura Castañeda|  Cree todas las carpetas de serie(persistencia, servicio, controlador, DTO)| Realizo la relación ManyToMany con los actores | Validaré que los actores ingresados al registrar una serie existan en la base de datos.|
| HU011| Juan Velasco |Consulte la base de dato de serie para realizar el llamado de todo. | Creo un servicio donde liste todas las series creadas y sus atributos.| Probare con un servicio GET para obtener las series.|


## Daily 4
📅 **Fecha:** 02-04-2025 ⏰ **Hora:** 7:00 PM

| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU007 | Laura Castañeda| Valide la creacion de peliculas con actores ya creados en la base de datos | Implementé un servicio que permite asociar un actor existente a una película ya creada.| Realizare pruebas unitarias de la creacion de peliculas con actores.|
| HU009 | Juan Velasco | Implementé el método obtener, que lista todos los actores junto con los títulos de las películas y series en las que han participado. | Validaré que al crear un actor, si se envían títulos de películas o series, estos existan y se vinculen correctamente con el actor. | Prepararé pruebas para verificar que se creen correctamente los actores y se muestren sus relaciones. |

## Daily 3
📅 **Fecha:** 30-03-2025 ⏰ **Hora:** 5:00 PM

| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU007 | Laura Castañeda| Cree todas las carpetas de pelicula (persistencia, servicio, controlador, DTO)| Realizo la relación ManyToMany con los actores | Validaré que los actores ingresados al registrar una película existan en la base de datos.|
| HU009 | Juan Velasco | Cree todas las carpetas de actor (persistencia, servicio, controlador, DTO) | Realizo la relación ManyToMany con pelicula y serie |  Implementaré el servicio para crear un actor, incluyendo su nombre, una lista de películas y una lista de series en las que ha participado. |

## Daily 2
📅 **Fecha:** 28-03-2025 ⏰ **Hora:** 8:00 PM

| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU001 | Laura Castañeda| Encripte exitosamente la contraseña en la base de datos. | Mejore el servicio con validaciones básicas (política de contraseña, correo único, celular valido, fecha de nacimiento valida). | Realizare pruebas unitarias del registro de usuarios.|
| HU002 | Juan Velasco |Realice el llamado a la base de datos para traer el email del usuario. | Cree el servicio de autenticación del usuario desencriptando la contraseña. | Realizar pruebas unitarias y que al hacer el POST de autenticación me traiga todos los datos del usuario. |

## Daily 1  
📅 **Fecha:** 26-03-2025 ⏰ **Hora:** 8:00 PM

| HU     | Desarrollador | ¿Qué hice?                                   |  ¿Qué hago?                       | ¿Qué voy a hacer?                    |
|--------|---------------|------------------------------------------------|----------------------------------|-------------------------------------|
| HU001 | Laura Castañeda| Cree todas las carpetas de usuario (persistencia, servicio, controlador, DTO) | Implementé el servicio para registrar nuevos usuarios sin validaciones de los datos |Encriptare la contraseña en la base de dato cuando se haga el registro.|
| HU002 | Juan Velasco |Realice el llamado a la base de datos para traer el email del usuario. | Cree el servicio de autenticación del usuario desencriptando la contraseña. | Realizar pruebas unitarias y que al hacer el POST de autenticación me traiga todos los datos del usuario. |

## SPRINT 1
| ID             | Historia | PHU | Sprint 1 | Responsable |
|----------------|----------|-----|----------|-------------|
| [HU001](HU001) | Registro de Usuario          | S | X | LAURA CASTAÑEDA | 
| [HU002](HU002) | Inicio de Sesión del usuario | S | X | JUAN VELASCO | 
| [HU007](HU007) | Registro de Peliculas | L | X |LAURA CASTAÑEDA |
| [HU008](HU008) | Registro de Series| L | X |LAURA CASTAÑEDA |
| [HU009](HU009) | Registro de Actores| L | X |JUAN VELASCO |
| [HU011](HU011) | Listar todas las peliculas| M | X | JUAN VELASCO |
| [HU012](HU012) | Listar todas las series| M | X | LAURA CASTAÑEDA |
| [HU013](HU013) | Listar todos los actores| M | X | JUAN VELASCO |
| [HU032](HU032) | Búsqueda por nombre de actor| L | X | LAURA CASTAÑEDA |



