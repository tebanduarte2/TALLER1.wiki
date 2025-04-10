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
En la implementación anterior del proyecto, la clase Rating está definida de la siguiente manera, en la cual podemos ver que dicha clase depende del ORM de Dgango en la funcion clean().
```python
class Rating(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)  # Ensures ratings are deleted when a student is deleted
    professor = models.ForeignKey(Professor, on_delete=models.CASCADE, related_name='ratings')  # Ensures ratings are deleted when a professor is deleted
    course = models.ForeignKey(Course, on_delete=models.CASCADE, default=1)  # Ensures ratings are linked to a course
    rating = models.IntegerField()
    review = models.TextField()

    class Meta:
        unique_together = ('student', 'professor', 'course')  # Ensure a student can only rate a professor for a specific course once

    def clean(self):
        # Ensure the course is taught by the professor
        if not self.professor.courses.filter(id=self.course.id).exists(): # en esta linea podemos ver la dependencia al ORM de Django y a la estructura del modelo professor ya que se hace uso de filter() y exist(). Y esto viola el principio de que una clase no puede depender de un objeto de bajo nivel.
            raise ValidationError(f"The course '{self.course}' is not taught by Professor {self.professor}.")

    def save(self, *args, **kwargs):
        # Call clean method before saving
        self.clean()
        super().save(*args, **kwargs)

    def __str__(self):  
        return f"{self.student} rated {self.professor} for {self.course}: {self.rating}"
```
```python
if not self.professor.courses.filter(id=self.course.id).exists():
```
En esta linea podemos ver la dependencia al ORM de Django y a la estructura del modelo professor ya que se hace uso de filter() y exist(). Y esto viola el principio de que una clase no puede depender de un objeto de bajo nivel.

### Inversión de dependencia: 
```python
class TeachingVerifier(ABC):
    @abstractmethod
    def professor_teaches_course(self, professor, course) -> bool:
        pass

class ORMTeachingVerifier(TeachingVerifier):
    def professor_teaches_course(self, professor, course) -> bool:
        return professor.courses.filter(id=course.id).exists()
    
class Rating(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    professor = models.ForeignKey(Professor, on_delete=models.CASCADE, related_name='ratings')
    course = models.ForeignKey(Course, on_delete=models.CASCADE, default=1)
    rating = models.IntegerField()
    review = models.TextField()

    verifier = ORMTeachingVerifier()

    class Meta:
        unique_together = ('student', 'professor', 'course')

    def clean(self):
        if not self.verifier.professor_teaches_course(self.professor, self.course):
            raise ValidationError(f"The course '{self.course}' is not taught by Professor {self.professor}.")

    def save(self, *args, **kwargs):
        self.clean()
        super().save(*args, **kwargs)
```
Para solucionarlo creamos una abstracción que seria la clase TeachingVerifier:
```python
class TeachingVerifier(ABC):
    @abstractmethod
    def professor_teaches_course(self, professor, course) -> bool:
        pass
```
Luego creamos la clase concreta de esa abstraccion que seria ORMTeachingVerifier:
```python
class ORMTeachingVerifier(TeachingVerifier):
    def professor_teaches_course(self, professor, course) -> bool:
        return professor.courses.filter(id=course.id).exists()

```
Por ultimo definimos la clase rating de nuevo pero ahora Clean() no dependerá de un objeto de bajo nivel, ya que con la abstracción de la clase TeachingVerifier logramos que dependa de este objeto de alto nivel que con su metodo abstracto nos da la seguridad de que Rating no se verá afectado por la otra clase concreta.
```python
class Rating(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    professor = models.ForeignKey(Professor, on_delete=models.CASCADE, related_name='ratings')
    course = models.ForeignKey(Course, on_delete=models.CASCADE, default=1)
    rating = models.IntegerField()
    review = models.TextField()

    verifier = ORMTeachingVerifier()

    class Meta:
        unique_together = ('student', 'professor', 'course')

    def clean(self):
        if not self.verifier.professor_teaches_course(self.professor, self.course):
            raise ValidationError(f"The course '{self.course}' is not taught by Professor {self.professor}.")

    def save(self, *args, **kwargs):
        self.clean()
        super().save(*args, **kwargs)
```
## Actividad 4:
### Aplicación patrón Factory:

![image](https://github.com/user-attachments/assets/1f394695-9c28-49bd-894f-a78133f5c6fd)
