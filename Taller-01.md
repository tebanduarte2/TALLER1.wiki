## Actividad 2:
### Aspectos por destacar:
_**1. 	Uso de Django:**_ Al ser un framework full-stack conocido y actualizado, tiene compatibilidad con múltiples navegadores y bases de datos, además de una estructura bien definida.

**_2.	Buena estructura de directorios:_** La estructura de los directorios del proyecto esta bien desarrollada, lo cual permite aumentar la mantenibilidad del proyecto.

_**3.	Uso de formularios personalizados de Django:**_ El uso de formularios facilita la validación y carga de datos; además, representa una ventaja en cuanto a escalabilidad y usabilidad de la página.

_**4.	Manejo de errores:**_ Se hace un uso correcto de mensajes de error que mejoran la experiencia del usuario al interactuar con la página.

_**5.	Uso de filtros en consultas:**_ Los filtros en las consultas optimizan las búsquedas en la base de datos, esto es beneficioso para el rendimiento de la página y la usabilidad del usuario. 

_**6.	Correcto nombramiento de las urls del proyecto:**_  Las urls tienen un nombre descriptivo y acorde a su funcionalidad lo que facilita su reutilización en plantillas y redirecciones, mejorando también la mantenibilidad del código.

### Aspectos por mejorar:
_**1.	Modularidad:**_  actualmente el proyecto es manejado con una sola app de Django, se podría hacer uso de aplicaciones independientes como:  
* _Users:_ Para la autenticación y gestión de usuarios.
* _Ratings:_ Para el sistema de calificaciones.
* _Management:_ Para la administración de profesores y cursos.

Para mejorar la modularidad y mantenibilidad del proyecto.

_**2.	Seguridad en plantillas HTML (falta de token CSRF):**_ Los HTML no cuentan con el token de seguridad de Django para prevenir ataques de Cross-Site Request Forgery (CSRF); por ende, se abre una brecha en la seguridad.

_**3.	Hace falta definición de roles:**_ Actualmente no se gestionan permisos para algunos roles como el de Student, cualquier usuario puede agregar Professors.

_**4.	Usabilidad:**_ Seria bueno agregar mas validaciones visuales para que las acciones sean más comprensibles para el usuario.

_**5.	Documentación:**_ Hace falta una mayor documentación del proyecto, por medio de comentarios, para explicar ciertas secciones del código.

## Actividad 3:

`    def clean(self):
        # Ensure the course is taught by the professor
        if not self.professor.courses.filter(id=self.course.id).exists():
            raise ValidationError(f"The course '{self.course}' is not taught by Professor {self.professor}.")`
