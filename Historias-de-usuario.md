## HU-01: Registro de usuario

Descripción:

Como usuario, quiero crear una cuenta con mi correo y contraseña para acceder a la aplicación.

Criterios de aceptación:

El usuario puede ingresar su correo y contraseña.

El sistema valida los datos ingresados.

Se muestra un mensaje de confirmación o error según el resultado.



## # HU-02: Inicio de sesión

Descripción:

Como usuario registrado, quiero iniciar sesión para acceder a mi cuenta.

Criterios de aceptación:

El usuario puede iniciar sesión con credenciales válidas.

Se muestra un mensaje cuando los datos son incorrectos.

Solo los usuarios autenticados pueden acceder a las funciones protegidas.



## HU-03: Reportar una mascota perdida

Descripción:

Como dueño de una mascota, quiero publicar un reporte de pérdida para que otras personas puedan ayudarme a encontrarla.

Criterios de aceptación:

El usuario puede registrar el tipo de animal, sus características y la fecha de pérdida.

Se validan los campos obligatorios.

El reporte queda asociado al usuario que lo creó y solo puede publicarse cuando tenga la información requerida.



## HU-04: Reportar un animal avistado

Descripción:

Como usuario, quiero registrar el avistamiento de un animal para ayudar a localizar a su posible dueño.

Criterios de aceptación:

El usuario puede registrar el tipo de animal y una descripción.

Se guarda la fecha y hora del avistamiento.

El reporte se identifica como un avistamiento y solo puede publicarse cuando esté completo.



## HU-05: Adjuntar fotografías

Descripción:

Como usuario, quiero agregar fotografías a mis reportes para facilitar la identificación de los animales.

Criterios de aceptación:

El usuario puede seleccionar una fotografía desde su dispositivo.

El sistema valida el formato y tamaño permitido.

La fotografía se almacena correctamente y se muestra en el reporte.



## HU-06: Registrar ubicación

Descripción:

Como usuario, quiero indicar la ubicación de un animal perdido o avistado para facilitar su búsqueda.

Criterios de aceptación:

El usuario puede seleccionar una ubicación en el mapa.

La ubicación puede modificarse antes de guardar el reporte.

Se muestra una ubicación aproximada para proteger la privacidad.



## HU-07: Consultar reportes

Descripción:

Como usuario, quiero consultar los reportes publicados para conocer los animales perdidos o avistados.

Criterios de aceptación:

Se muestra una lista de reportes publicados.

Cada reporte presenta una fotografía, el tipo de animal y la fecha.

El usuario puede seleccionar un reporte para ver sus detalles.



## HU-08: Visualizar reportes en el mapa

Descripción:

Como usuario, quiero visualizar los reportes en un mapa para conocer las zonas donde se han perdido o visto animales.

Criterios de aceptación:

El mapa muestra las ubicaciones aproximadas de los reportes publicados.

Cada reporte aparece mediante un marcador.

Al seleccionar un marcador, se muestra información básica del animal.



## HU-09: Contactar al autor de un reporte

Descripción:

Como usuario registrado, quiero contactar al autor de un reporte para obtener más información sobre un animal.

Criterios de aceptación:

El usuario puede enviar un mensaje privado al autor del reporte.

El mensaje se entrega únicamente a los usuarios correspondientes.

No se muestran públicamente datos personales de contacto.



## HU-10: Actualizar el estado de un reporte

Descripción:

Como autor de un reporte, quiero marcarlo como resuelto cuando la mascota haya sido encontrada o reunida con su familia.

Criterios de aceptación:

El autor puede cambiar el estado del reporte a resuelto.

El cambio se refleja en la publicación.

Otros usuarios no pueden modificar el estado de reportes ajenos.

Consideraciones generales

Todas las historias deberán cumplir con las siguientes condiciones antes de considerarse terminadas:

Validar los datos ingresados.

Manejar los errores de forma adecuada.

Verificar los permisos y la seguridad de acceso.

Realizar las pruebas correspondientes.

Revisar el código antes de incorporarlo a la rama principal.