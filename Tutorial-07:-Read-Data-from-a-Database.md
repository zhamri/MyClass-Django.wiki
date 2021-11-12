## Modify App_Soc/`views.py`
```python
from django.shortcuts import render
from .models import Student


def student_report(request):
    student_list = Student.objects.all()
    return render(request, 'App_Soc/student_report.html', context={'student_list': student_list})
``` 


## Modify `student_report.html` file
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Reporting</title>
</head>
<body>

<h1>List of Student</h1>
<table>
    <tr>
        <th>Matric No</th>
        <th>Name</th>
    </tr>
    {% for student in student_list %}
        <tr>
            <td>{{ student.matric_no }}</td>
            <td>{{ student.name }}</td>
        </tr>
    {% endfor %}
</table>

</body>
</html>
```

## Run
```
http://127.0.0.1:8000/pkob/student_report/
```