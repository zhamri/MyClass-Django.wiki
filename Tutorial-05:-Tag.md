## Create `student_report.html` file
> App_Soc/templates/App_Soc/student_report.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Reporting</title>
</head>
<body>
<ol>
    {% for student in student_list %}
        <li>{{ student }}</li>
    {% endfor %}
</ol>
</body>
</html>
```

## Update App_Soc/`views.py`
```python
from django.shortcuts import render


def student_report(request):
    student_list = ["Ali", "Abu", "Ramli"]
    return render(request, 'App_Soc/student_report.html', context={'student_list': student_list})
``` 

## Update App_Soc/`urls.py`
```python
from django.urls import path
from . import views

urlpatterns = [
    path('student/', views.student),
    path('lecturer/', views.lecturer),
    path('student_report/', views.student_report),
]
```

## Run
```
http://127.0.0.1:8000/pkob/student_report/
```