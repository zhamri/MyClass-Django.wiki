## Create App_Customer/templates/App_Customer/`base.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}{% endblock %}</title>
</head>
<body>
This will be your main menu later on
{% block content %}
{% endblock %}
</body>
</html>
``` 

## Create App_Customer/templates/App_Customer/`index.html`
```html
{% extends "App_Customer/base.html" %}

{% block title %}
    All Customer
{% endblock %}

{% block content %}
    <h1>List of Customer</h1>
    <table>
        <tr>
            <th>IC No</th>
            <th>Name</th>
        </tr>
        {% for customer in customers %}
            <tr>
                <td><a href="{% url "customer-detail" customer.ic_no %}">{{ customer.ic_no }}</a></td>
                <td>{{ customer.name }}</td>
            </tr>
        {% endfor %}
    </table>
{% endblock %}
```

## Create App_Customer/templates/App_Customer/`customer_detail.html`
```html
{% extends "App_Customer/base.html" %}

{% block title %}
    {{ customer.ic_no }}
{% endblock %}

{% block content %}
    <h1>{{ customer.ic_no }}</h1>
    <h1>{{ customer.name }}</h1>
    <h1>{{ customer.income }}</h1>
{% endblock %}
```

## Update App_Customer/`views.py`
```python
from django.shortcuts import render
from .models import Customer


def index(request):
    customers = Customer.objects.all()
    return render(request, 'App_Customer/index.html', context={'customers': customers})


def customer_detail(request, ic_no):
    customer = Customer.objects.get(pk=ic_no)     # pk='primary key'
    return render(request, 'App_Customer/customer_detail.html', context={'customer': customer})
```

## Update PKOB/`urls.py`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('pkob/', include('App_Customer.urls')),
]
```

## Create App_Customer/`urls.py`
```python
from django.urls import path
from . import views

urlpatterns = [
    path('customer/', views.index),
    path('<int:ic_no>', views.customer_detail, name="customer-detail"),
]
```

## Run
```
http://127.0.0.1:8000/pkob/customer/

http://127.0.0.1:8000/pkob/123

http://127.0.0.1:8000/pkob/123456789012
```