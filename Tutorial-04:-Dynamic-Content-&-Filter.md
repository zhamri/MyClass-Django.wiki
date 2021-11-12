## Create `lecturer.html` file
> App_Soc/templates/App_Soc/lecturer.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student Page</title>
</head>
<body>
<h1>This is the lecturer page</h1>
<h3>{{ name|title }}</h3>
<h3>{{ school }}</h3>
</body>
</html>
```


## Update App_Soc/`views.py`
```python
from django.shortcuts import render


def lecturer(request):
    name = "zhamri che ani"
    school = "School of Computing"
    return render(request, 'App_Soc/lecturer.html',  context={'name': name, 'school': school})
```

## Run
```
http://127.0.0.1:8000/pkob/lecturer/
```