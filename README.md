# Ex02 Django ORM Web Application
## Date: 13/12/2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM

<img width="2688" height="1512" alt="FWAD exp2 ER" src="https://github.com/user-attachments/assets/92de383e-d044-497c-bc3c-56c4624a384b" />

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM

## PROGRAM:

### `models.py`
```python
from django.db import models
from django.contrib import admin

class CourseRegistration(models.Model):
    reg_id = models.CharField(max_length=20, primary_key=True)
    student_name = models.CharField(max_length=100)
    register_no = models.CharField(max_length=20)
    course_code = models.CharField(max_length=20)
    course_name = models.CharField(max_length=100)

class CourseRegistrationAdmin(admin.ModelAdmin):
    list_display = ('reg_id', 'student_name', 'register_no', 'course_code', 'course_name')
```

### `admin.py`
```python
from django.contrib import admin
from .models import CourseRegistration, CourseRegistrationAdmin

admin.site.register(CourseRegistration, CourseRegistrationAdmin)
```

## OUTPUT
<img width="2688" height="1512" alt="FWAD exp 2" src="https://github.com/user-attachments/assets/2423e8d5-b634-480f-bf0e-949e80d78a52" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
