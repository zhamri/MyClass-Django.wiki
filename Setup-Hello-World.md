## Create new App
```
$ python3 manage.py startapp App_Soc
```

## App_Soc views.py
```
from django.shortcuts import render
from django.http import HttpResponse


def student(request):
    return HttpResponse("Hello My Students")
```

## App_Soc urls.py
```
from django.urls import path
from . import views

urlpatterns = [
    path('student/', views.student),
]
```

## Project urls.py
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('soc/', include('App_Soc.urls')),
]
```