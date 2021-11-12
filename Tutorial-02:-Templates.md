## Update PKOB/`settings.py`
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'App_Soc',
]
```

## Create Templates Folder
```
App_Soc/templates/App_Soc
```

## Create `student.html` file
> App_Soc/templates/App_Soc/student.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student Page</title>
</head>
<body>
<h1>This is the student page</h1>
<h3>Student Soc</h3>
</body>
</html>
```

## Update App_Soc/`views.py`
```python
def student(request):
    return render(request, 'App_Soc/student.html')
```

## Run
```
http://127.0.0.1:8000/pkob/student/
```

## References
1. https://djangobook.com/mdj2-django-templates/