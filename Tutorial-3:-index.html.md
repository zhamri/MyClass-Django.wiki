## Create `index.html` file
>[project_folder]/templates/index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>PKOB</title>
</head>
<body>
<h1>Hello Pusat Kawalan Operasi Bencana</h1>
</body>
</html>
```

## Create PKOB/views.py
```
from django.shortcuts import render


def index(request):
    return render(request, 'index.html')
```

## Update PKOB/urls.py
```
from django.contrib import admin
from django.urls import path, include

from PKOB import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.index),
    path('pkob/', include('App_Soc.urls')),
]
```

## Run
```
http://127.0.0.1:8000/
```

