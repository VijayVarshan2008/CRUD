# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 14/112/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

students/models.py
```
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    age = models.IntegerField()
    course = models.CharField(max_length=100)

    def __str__(self):
        return self.name
```
students/admin.py
```
from django.contrib import admin
from .models import Student

admin.site.register(Student)
```
students/urls.py
```

from django.urls import path
from . import views

urlpatterns = [
    path('', views.student_list, name='student_list'),
    path('add/', views.add_student, name='add_student'),
    path('edit/<int:id>/', views.edit_student, name='edit_student'),
    path('delete/<int:id>/', views.delete_student, name='delete_student'),
]
```
student/views.py
```

from django.shortcuts import render, redirect, get_object_or_404
from django.contrib import messages
from .models import Student


def student_list(request):
    query = request.GET.get('q', '')

    students = Student.objects.all().order_by('-id')

    if query:
        students = students.filter(name__icontains=query) | students.filter(email__icontains=query)

    total_students = Student.objects.count()
    total_courses = Student.objects.values('course').distinct().count()

    context = {
        'students': students,
        'total_students': total_students,
        'total_courses': total_courses,
        'query': query,
    }

    return render(request, 'student_list.html', context)


def add_student(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            email=request.POST['email'],
            age=request.POST['age'],
            course=request.POST['course']
        )
        messages.success(request, 'Student added successfully!')
        return redirect('student_list')

    return render(request, 'add_student.html')


def edit_student(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.age = request.POST['age']
        student.course = request.POST['course']
        student.save()

        messages.success(request, 'Student updated successfully!')
        return redirect('student_list')

    return render(request, 'edit_student.html', {'student': student})


def delete_student(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.delete()
        messages.success(request, 'Student deleted successfully!')

    return redirect('student_list')
```
StudentManagemnt/settings.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'students',
]

```
StudentManagment/urlss.py
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```


## OUTPUT

<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/437aef67-b359-4595-be02-e5ea39897b21" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


