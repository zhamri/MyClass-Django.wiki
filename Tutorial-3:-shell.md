```python
(venv) PKOB % python3 manage.py shell
Python 3.10.0 (default, Oct 13 2021, 06:45:00) [Clang 13.0.0 (clang-1300.0.29.3)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from App_Customer.models import Customer
>>> Customer.objects.all()
<QuerySet []>
```