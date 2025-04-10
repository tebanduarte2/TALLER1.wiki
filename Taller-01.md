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
En este caso usamos el patrón Factory en las clases Student y Professor, para encapsular la lógica de creación de estos objetos y de esta forma mejorar la escalabilidad y mantenibilidad del proyecto ya que estas son reutilizables y se podrían usar los factories en varias partes del proyecto sin necesidad de repetir código.

![image](https://github.com/user-attachments/assets/1f394695-9c28-49bd-894f-a78133f5c6fd)
![image](https://github.com/user-attachments/assets/fe139202-5930-4a0d-8f50-56af8897f9c4)


## Actividad 5:
```python
from django.shortcuts import render, redirect, get_object_or_404
from django.views import View
from django.views.generic import TemplateView, ListView, DetailView, FormView
from django.contrib.auth.views import LoginView, LogoutView
from django.contrib.auth import login
from django.contrib import messages
from django.urls import reverse_lazy
from django.db.models import Count, Prefetch, Q
from django.contrib.auth.mixins import LoginRequiredMixin
from .factories.student_factory import StudentFactory
from .factories.professor_factory import ProfessorFactory
from django.core.exceptions import ValidationError

from .models import Professor, Rating, Course
from .forms import StudentLoginForm, StudentRegistrationForm


class HomeView(TemplateView):
    template_name = 'fourStars/home.html'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['search'] = True
        return context


class AboutView(TemplateView):
    template_name = 'fourStars/about.html'


class RegisterView(FormView):
    template_name = 'fourStars/register.html'
    form_class = StudentRegistrationForm
    success_url = reverse_lazy('home')

    def form_valid(self, form):
        try:
            data = form.cleaned_data
            user = StudentFactory.create(
                first_name=data['first_name'],
                last_name=data['last_name'],
                email=data['email'],
                password=data['password1']
            )
            login(self.request, user)
            messages.success(self.request, f'Bienvenido {user.first_name}, tu cuenta ha sido creada.')
        except ValidationError as e:
            form.add_error('email', e.message)
            return self.form_invalid(form)

        return super().form_valid(form)


class StudentLoginView(LoginView):
    form_class = StudentLoginForm
    template_name = 'fourStars/login.html'

    def form_valid(self, form):
        user = form.get_user()
        login(self.request, user)
        messages.success(self.request, f"¡Bienvenido de nuevo, {user.first_name}!")
        return super().form_valid(form)

    def get_success_url(self):
        return reverse_lazy('home')


class StudentLogoutView(LogoutView):
    next_page = reverse_lazy('home')


class ProfessorListView(ListView):
    model = Professor
    template_name = 'fourStars/professors.html'
    context_object_name = 'professors'

    def get_queryset(self):
        search_query = self.request.GET.get('search', '')
        queryset = Professor.objects.prefetch_related('ratings', 'courses').all()

        if search_query:
            queryset = queryset.filter(
                Q(first_name__icontains=search_query) |
                Q(last_name__icontains=search_query) |
                Q(courses__name__icontains=search_query)
            ).distinct()

        return queryset

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['professors'] = [
            {
                'professor': p,
                'average_rating': p.average_rating,
                'ratings_count': p.ratings.count(),
                'courses': p.courses.all(),
            }
            for p in context['professors']
        ]
        context['search_query'] = self.request.GET.get('search', '')
        return context


class ProfessorDetailView(DetailView):
    model = Professor
    template_name = 'fourStars/professorView.html'
    context_object_name = 'professor'
    pk_url_kwarg = 'professor_id'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        professor = self.object

        rating_distribution = (
            professor.ratings.values('rating')
            .annotate(count=Count('rating'))
            .order_by('-rating')
        )
        total_ratings = sum(item['count'] for item in rating_distribution) or 1

        context['ratings_distribution'] = [
            {
                'stars': i,
                'percentage': next((item['count'] / total_ratings * 100 for item in rating_distribution if item['rating'] == i), 0),
                'count': next((item['count'] for item in rating_distribution if item['rating'] == i), 0),
            }
            for i in range(5, 0, -1)
        ]
        context['ratings'] = professor.ratings.select_related('student').all()
        context['ratings_count'] = professor.ratings.count()
        context['courses'] = professor.courses.all()
        return context



class AddProfessorView(LoginRequiredMixin, View):
    template_name = 'fourStars/addProfessor.html'

    def get(self, request):
        return render(request, self.template_name, {
            'courses': Course.objects.all()
        })

    def post(self, request):
        first_name = request.POST.get('first_name')
        last_name = request.POST.get('last_name')
        email = request.POST.get('email')
        selected_courses = request.POST.getlist('cursos')
        selected_courses_obj = Course.objects.filter(id__in=selected_courses)

        try:
            professor = ProfessorFactory.create(first_name, last_name, email, selected_courses_obj)
        except ValueError as e:
            return render(request, self.template_name, {
                'courses': Course.objects.all(),
                'error': str(e),
                'first_name': first_name,
                'last_name': last_name,
                'email': email,
                'selected_courses': selected_courses_obj,
            })
        except Exception:
            return render(request, self.template_name, {
                'courses': Course.objects.all(),
                'error': 'Error al crear el profesor. Verifica que el correo sea único.',
                'first_name': first_name,
                'last_name': last_name,
                'email': email,
                'selected_courses': selected_courses_obj,
            })
        return redirect('professors')


class ProfessorRatingView(LoginRequiredMixin, View):
    template_name = 'fourStars/professorRating.html'

    def get(self, request, professor_id):
        professor = get_object_or_404(Professor, id=professor_id)
        return render(request, self.template_name, {
            'professor': professor,
            'opciones': range(1, 6),
            'student_name': request.user.first_name,
        })

    def post(self, request, professor_id):
        professor = get_object_or_404(Professor, id=professor_id)
        student = request.user
        course_id = request.POST.get('course')
        rating_value = request.POST.get('rating')
        review_text = request.POST.get('review')

        if not course_id:
            return render(request, self.template_name, {
                'professor': professor,
                'opciones': range(1, 6),
                'error': "Debe seleccionar una materia",
            })

        course = get_object_or_404(Course, id=course_id)
        if course not in professor.courses.all():
            return render(request, self.template_name, {
                'professor': professor,
                'opciones': range(1, 6),
                'error': "La materia seleccionada no es impartida por este profesor.",
            })

        if not rating_value:
            return render(request, self.template_name, {
                'professor': professor,
                'opciones': range(1, 6),
                'error': "Debe seleccionar una calificación",
            })

        Rating.objects.update_or_create(
            student=student,
            professor=professor,
            course=course,
            defaults={
                'rating': rating_value,
                'review': review_text,
            }
        )
        return redirect('professor_view', professor_id=professor.id)
```