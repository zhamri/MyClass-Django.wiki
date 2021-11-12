## Get a record
```python
>>> from App_Customer.models import Customer
>>> Customer.objects.all()[0]
<Customer: 123-Akmal Fikri Zhamri, 5000>
>>> Customer.objects.all()[1]
<Customer: 123456789012-Zhamri che Ani, 2000>
>>> Customer.objects.all()[1].name
'Zhamri che Ani'
>>> customer=Customer.objects.all()[1]
>>> customer.name
'Zhamri che Ani'
```

## Search a record
```python
>>> Customer.objects.get(ic_no=123)
<Customer: 123-Akmal Fikri Zhamri, 5000>
```

## Using Filter
```python
>>> Customer.objects.filter(name="Zhamri che Ani")
<QuerySet [<Customer: 123456789012-Zhamri che Ani, 2000>]>

>>> Customer.objects.filter(income__lte=20)
<QuerySet []>
>>> Customer.objects.filter(income__lte=4000)
<QuerySet [<Customer: 123456789012-Zhamri che Ani, 2000>]>

>>> Customer.objects.filter(name__icontains="akmal")
<QuerySet [<Customer: 123-Akmal Fikri Zhamri, 5000>]>
>>> Customer.objects.filter(name__icontains="zhamri")
<QuerySet [<Customer: 123-Akmal Fikri Zhamri, 5000>, <Customer: 123456789012-Zhamri che Ani, 2000>]>

>>> Customer.objects.filter(income__lte=4000, name__icontains="akmal")
<QuerySet []>
```

## `OR` statement
```python
>>> from django.db.models import Q
>>> Customer.objects.filter(Q(income__lte=4000) | Q(name__icontains="akmal"))
<QuerySet [<Customer: 123-Akmal Fikri Zhamri, 5000>, <Customer: 123456789012-Zhamri che Ani, 2000>]>

```

## `OR` and `AND` statement
```python
>>> Customer.objects.filter(Q(income__lte=4000) | Q(name__icontains="akmal"), Q(poskod=2))
<QuerySet []>

```

## References
1. https://docs.djangoproject.com/en/3.2/topics/db/queries/
1. https://django-filter.readthedocs.io/en/stable/