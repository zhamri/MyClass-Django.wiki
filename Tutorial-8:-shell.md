## Run shell
```python
(venv) PKOB % python3 manage.py shell
Python 3.10.0 (default, Oct 13 2021, 06:45:00) [Clang 13.0.0 (clang-1300.0.29.3)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> 
```

## Display all objects
```python
>>> from App_Customer.models import Customer
>>> Customer.objects.all()
<QuerySet []>
```

## Add a new record
```python
>>> from App_Customer.models import Customer
>>> zhamri=Customer(ic_no="123456789012", name="Zhamri che Ani", phone_no="0194567890", poskod="06010")
>>> zhamri.save()
>>> 
>>> 
>>> Customer.objects.all()
<QuerySet [<Customer: Customer object (123456789012)>]>
>>> 

```