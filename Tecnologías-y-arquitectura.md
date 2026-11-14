### Tecnologías propuestas

Para el desarrollo de Huellitas Bolivia se utilizarán las siguientes tecnologías:

- **Flutter y Dart:** desarrollo de la aplicación móvil para Android y, posteriormente, iOS.
- **Supabase:** autenticación de usuarios, base de datos y almacenamiento de fotografías.
- **PostgreSQL y PostGIS:** almacenamiento de información y consultas de ubicaciones geográficas.
- **Riverpod:** gestión del estado de la aplicación.
- **go_router:** navegación entre las diferentes pantallas.
- **OpenStreetMap y flutter_map:** visualización de mapas y ubicación de reportes.
- **Figma:** diseño de las interfaces de usuario.
- **GitHub:** control de versiones, documentación y gestión de tareas.

Estas tecnologías son propuestas iniciales y podrán ajustarse según las necesidades del proyecto.

### ¿Por qué Flutter?

Flutter permite desarrollar aplicaciones para diferentes plataformas utilizando una misma base de código. Además, facilita el desarrollo y las pruebas mediante Hot Reload.

### ¿Por qué Supabase?

Supabase proporciona servicios de autenticación, base de datos y almacenamiento sin necesidad de desarrollar inicialmente un servidor propio.

**Su plan gratuito incluye:**

- 500 MB de base de datos.
- 1 GB de almacenamiento de archivos.
- 50.000 usuarios activos mensuales.
- 5 GB de transferencia normal y 5 GB de transferencia en caché.
- Hasta 2 proyectos activos.
- Un límite máximo de 50 MB por archivo.

**Limitaciones:** los proyectos gratuitos pueden pausarse después de 7 días de inactividad y no incluyen copias de seguridad automáticas.

Para aprovechar el almacenamiento, se optimizará el tamaño de las fotografías antes de subirlas.

*Los límites corresponden al plan gratuito consultado en noviembre de 2026 y pueden cambiar.*

### Arquitectura propuesta

Se utilizará Clean Architecture, organizada por funcionalidades y dividida en tres capas:

- **Presentation:** contiene las pantallas y la gestión de estados.
- **Domain:** define las entidades y reglas del negocio.
- **Data:** permite acceder a la base de datos y a servicios externos.

Esta arquitectura ayudará a mantener el código organizado, facilitar las pruebas y permitir el trabajo en equipo.

Se aplicará de forma flexible, evitando agregar complejidad innecesaria.

### Seguridad

Para proteger la información de los usuarios se implementarán las siguientes medidas:

- Autenticación para acceder a las funciones protegidas.
- Políticas RLS para controlar el acceso a los datos.
- Validación de formularios y fotografías.
- Protección de información personal y claves privadas.
- Visualización de ubicaciones aproximadas.
- Controles para prevenir publicaciones abusivas.
- Pruebas para detectar errores y accesos no autorizados.
