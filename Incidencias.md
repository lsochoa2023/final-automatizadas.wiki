# Incidencias Por Datos Inválidos
| No. |FUNCIONALIDAD                          | DETALLE                                                                                              |
|-----|---------------------------------------|------------------------------------------------------------------------------------------------------|
|  1  | Edición de titulo de Post             |  Permite modificar el título del Post con data vacía.                                                |  
|  2  | Edición de titulo de Post             |  Permite todo tipo de carácter, al igual que solo números y de 1 solo dígito.                        |  
|  3  | Editar título  y detalle  de Post     | Se inyectó por faker 500 caracteres del alfabeto, no lo guardó, pero no muestra alerta al usuario.   |  
|  4  | Editar Perfil  de usuario             | Permite editar perfila con un solo carácter.                                                         | 
|  5  | Cambio de contraseña                  | No es una contraseña segura, porque permite crearla de solo letras, sin números ni caracteres especiales. | 
|  6  | Recuperar contraseña                  | En ocasiones se queda en un bucle  cuando se solicita el cambio de contraseña.                       |   
|  7  | Recuperar contraseña                  | Al tratar recuperar contraseña de un correo no creado, saca el mensaje "Too many attempts try again in an hour" |   
| 8   | Editar email de perfil                | Deja modificar el email del perfil, esto no debería permitirse, porque deja al usuario sin acceso.|
| 9   | Crear Página                          | Al crear una página no deja guardar con un título superior a 500 caracteres, pero el textarea no debería deja tipear más caracteres de los permitidos. |
| 10  | Crear Página                          | Las páginas se crean sin título. A percepción personal considero el título de la página como campo requerido|
| 11  | Crear Página                          | Los títulos no deberían repetirse en las páginas                                                       |   
| 12  | Crear Página                          |  Permite crear páginas con título y detalle vacío |       
