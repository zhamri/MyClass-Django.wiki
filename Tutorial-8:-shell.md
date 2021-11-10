## App_Customer/models.py
```python
from django.db import models


class Customer(models.Model):
    ic_no = models.IntegerField(primary_key=True, verbose_name='No. Kad Pengenalan')
    name = models.CharField(max_length=100, verbose_name='Nama', blank=False)
    phone_no = models.IntegerField(verbose_name='No. Telefon', blank=False)
    address1 = models.CharField(max_length=100, verbose_name='Alamat 1')
    address2 = models.CharField(max_length=100, verbose_name='Alamat 2')
    city = models.CharField(max_length=20, verbose_name='Bandar')
    mukim = models.CharField(max_length=20, verbose_name='Mukim')
    parlimen = models.CharField(max_length=20, verbose_name='Parlimen')
    state = models.CharField(max_length=20, verbose_name='Negeri')
    poskod = models.IntegerField(verbose_name='Poskod')
```

## Run shell
```python
(venv) PKOB % python3 manage.py shell
Python 3.10.0 (default, Oct 13 2021, 06:45:00) [Clang 13.0.0 (clang-1300.0.29.3)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> 
```
> Use quit() or Ctrl-D to exit

## Display all objects
```python
>>> from App_Customer.models import Customer
>>> Customer.objects.all()
<QuerySet []>
```

## Add new records
```python
>>> from App_Customer.models import Customer
>>> zhamri=Customer(ic_no="123456789012", name="Zhamri che Ani", phone_no="0194567890", poskod="06010")
>>> zhamri.save()
>>> akmal=Customer(ic_no="223456789012", name="Akmal Fikri Zhamri", phone_no="0194567891", poskod="06010")
>>> akmal.save()
>>> 
>>> 
>>> Customer.objects.all()
<QuerySet [<Customer: Customer object (123456789012)>, <Customer: Customer object (223456789012)>]>
>>> 
```



## References
1. https://docs.djangoproject.com/en/3.2/ref/validators/
