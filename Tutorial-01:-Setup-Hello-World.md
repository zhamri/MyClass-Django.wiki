## Create new App
```
$ python3 manage.py startapp App_Soc
```

## Update App_Soc/`views.py`
```python
from django.shortcuts import render
from django.http import HttpResponse


def student(request):
    return HttpResponse("Hello My Students")
```

## Create App_Soc/`urls.py`
```python
from django.urls import path
from . import views

urlpatterns = [
    path('student/', views.student),
]
```

## Update PKOB/`urls.py`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('pkob/', include('App_Soc.urls')),
]
```

## Run
```
http://127.0.0.1:8000/pkob/student/
```