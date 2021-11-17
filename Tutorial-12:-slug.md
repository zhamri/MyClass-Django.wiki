## Update App_Customer/`models.py`
```python
...
...
from django.urls import reverse


class Customer(models.Model):
	...
	...

    def get_absolute_url(self):	
        return reverse('customer_detail', args=[self.slug])
```
> self.slug


## Update App_Customer/`urls.py`
```python
urlpatterns = [
    path('customer/', views.index),
    path('customer/<slug:slug>', views.customer_detail, name="customer_detail"),
]
```
> slug:slug