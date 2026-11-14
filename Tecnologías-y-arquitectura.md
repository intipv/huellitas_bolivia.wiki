<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>Tecnologías propuestas</span></h2>
Tecnología | Uso en el proyecto
-- | --
Flutter y Dart | Desarrollo de la aplicación móvil para Android y posteriormente iOS.
Supabase | Autenticación, base de datos y almacenamiento de fotografías.
PostgreSQL y PostGIS | Almacenamiento de información y consultas de ubicaciones.
Riverpod | Gestión del estado de la aplicación.
go_router | Navegación entre pantallas.
OpenStreetMap + flutter_map | Visualización de mapas y reportes geográficos.
Figma | Diseño de interfaces.
GitHub | Control de versiones, documentación y gestión de tareas.

<h2><span>¿Por qué Flutter?</span></h2><p><span>Permite desarrollar aplicaciones multiplataforma utilizando una misma base de código. Además, facilita las pruebas de interfaces mediante Hot Reload.</span></p><h2><span>¿Por qué Supabase?</span></h2><p><span>Permite implementar autenticación, almacenamiento de imágenes y una base de datos PostgreSQL sin crear inicialmente un servidor propio.</span></p><p><span>Su plan gratuito ofrece:</span></p><ul data-spread="false"><li><p><span>500 MB de base de datos.</span></p></li><li><p><span>1 GB para archivos.</span></p></li><li><p><span>50.000 usuarios activos mensuales.</span></p></li><li><p><span>10 GB de transferencia mensual, divididos entre tráfico normal y en caché.</span></p></li></ul><p><strong><span>Limitaciones:</span></strong><span> el almacenamiento es reducido para muchas fotografías, los proyectos gratuitos pueden pausarse por inactividad y no incluyen copias de seguridad automáticas.</span></p><p><span>Para optimizar los recursos, se buscará comprimir fotografías y controlar el tamaño de los archivos.</span></p><h2><span>Arquitectura propuesta</span></h2><p><span>Se utilizará Clean Architecture, organizada por funcionalidades y separando tres capas:</span></p><ul data-spread="false"><li><p><strong><span>Presentation:</span></strong><span> pantallas y estados.</span></p></li><li><p><strong><span>Domain:</span></strong><span> entidades y reglas del negocio.</span></p></li><li><p><strong><span>Data:</span></strong><span> repositorios y acceso a Supabase.</span></p></li></ul><p><span>Esta organización ayudará a mantener el código ordenado, facilitar las pruebas y trabajar en equipo.</span></p><h2><span>Seguridad</span></h2><p><span>Desde el inicio se considerarán las siguientes medidas:</span></p><ul data-spread="false"><li><p><span>Autenticación de usuarios.</span></p></li><li><p><span>Políticas de acceso RLS en Supabase.</span></p></li><li><p><span>Protección de fotografías e información personal.</span></p></li><li><p><span>Validación de datos y archivos.</span></p></li><li><p><span>Ubicaciones públicas aproximadas.</span></p></li><li><p><span>Protección de claves privadas.</span></p></li><li><p><span>Pruebas de seguridad y control de publicaciones abusivas.</span></p></li></ul><!--EndFragment-->
</body>
</html>