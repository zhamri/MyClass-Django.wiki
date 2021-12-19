## Update App_Customer/`views.py`

```python
...
...
from django.db.models import Avg, Min, Max, Sum


def index(request):
    customers = Customer.objects.all().order_by("-name")  # descending
    total_customer = customers.count()
    total_salary = customers.aggregate(Sum("income"))
    average_salary = customers.aggregate(Avg("income"))
    min_salary = customers.aggregate(Min("income"))
    max_salary = customers.aggregate(Max("income"))
    min_max_salary = customers.aggregate(Min("income"), Max("income"))

    return render(request, 'App_Customer/index.html', context={
        'customers': customers,
        'total_customer': total_customer,
        'total_salary': total_salary,
        'average_salary': average_salary,
        'min_salary': min_salary,
        'max_salary': max_salary,
        'min_max_salary': min_max_salary,
    })

...
...
```

## Update App_Customer/templates/App_Customer/`index.html`
```python
...
...
  <h1>Total Customer: {{ total_customer }}</h1>
  <h1>Total Salary: {{ total_salary.income__sum }}</h1>
  <h1>Average Salary: {{ average_salary.income__avg }}</h1>
  <h1>Min Salary: {{ min_salary.income__min }}</h1>
  <h1>Max Salary: {{ max_salary.income__max }}</h1>
  <h1>Min Max Salary: {{ min_max_salary.income__min }} - {{ min_max_salary.income__max }}</h1>
...
...
```

## Run
```
http://127.0.0.1:8000/pkob/customer/
```

## References
1. https://docs.djangoproject.com/en/4.0/topics/db/aggregation/