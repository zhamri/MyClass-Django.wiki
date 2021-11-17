## Update App_Customer/`models.py`
```python
...
...
from django.urls import reverse


class Customer(models.Model):
	...
	...

    def get_absolute_url(self):
        return reverse('customer_detail', args=[self.ic_no])	
```

## Update App_Customer/templates/App_Customer/`index.html`
```html
...
...
    <td><a href="{{ customer.get_absolute_url }}">{{ customer.ic_no }}</a></td>
...
...

```
> customer.get_absolute_url  


## Update App_Customer/`urls.py`
```python
urlpatterns = [
    path('customer/', views.index),
    path('customer/<int:ic_no>', views.customer_detail, name="customer_detail"),
]
```


## Run
```
http://127.0.0.1:8000/pkob/customer/

http://127.0.0.1:8000/pkob/customer/123

http://127.0.0.1:8000/pkob/customer/123456789012
```