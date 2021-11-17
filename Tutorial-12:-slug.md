## Update App_Customer/`models.py`
```python
...
...
from django.utils.text import slugify

class Customer(models.Model):
    ...
    ...
    slug = models.SlugField(default="", null=False)


    ...
    ...
    def get_absolute_url(self):	
        return reverse('customer_detail', args=[self.slug])

    def save(self, *args, **kwargs):
        self.slug = slugify(self.name)
        super().save(*args, **kwargs)
```
> self.slug


## Update a record
```python
>>> from App_Customer.models import Customer
>>> Customer.objects.get(name="Akmal Fikri Zhamri").save()
```

## Display the `slug`
```python
>>> Customer.objects.get(name="Akmal Fikri Zhamri").slug
'akmal-fikri-zhamri'
```


## Update App_Customer/`urls.py`
```python
urlpatterns = [
    path('customer/', views.index),
    path('customer/<slug:slug>', views.customer_detail, name="customer_detail"),
]
```
> slug:slug

## Update App_Customer/`views.py`
```python
...
...

def customer_detail(request, slug):
    customer = Customer.objects.get(slug=slug) 
    return render(request, 'App_Customer/customer_detail.html', context={'customer': customer})

```
> slug, slug=slug


## Run
```
http://127.0.0.1:8000/pkob/customer/

http://127.0.0.1:8000/pkob/customer/akmal-fikri-zhamri

http://127.0.0.1:8000/pkob/customer/zhamri-che-ani
```