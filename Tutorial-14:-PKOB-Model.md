## Customer Model
```python
from django.db import models
from django.urls import reverse
from django.utils.text import slugify
from django.core.validators import MinLengthValidator


class Customer(models.Model):
    ic_no = models.CharField(primary_key=True, max_length=12, verbose_name='No. Kad Pengenalan')
    name = models.CharField(max_length=100, verbose_name='Nama', blank=False, validators=[MinLengthValidator(5)])
    phone_no = models.CharField(max_length=11, verbose_name='No. Telefon', blank=False)
    address1 = models.CharField(max_length=100, verbose_name='Alamat 1')
    address2 = models.CharField(max_length=100, verbose_name='Alamat 2')
    city = models.CharField(max_length=20, verbose_name='Bandar')
    mukim = models.CharField(max_length=20, verbose_name='Mukim')
    parlimen = models.CharField(max_length=20, verbose_name='Parlimen')
    state = models.CharField(max_length=20, verbose_name='Negeri')
    poskod = models.CharField(max_length=5, verbose_name='Poskod')
    job = models.CharField(default="", max_length=100, verbose_name='Nama')
    income = models.IntegerField(default=0, verbose_name='Pendapatan')
    dependents = models.IntegerField(default=0, verbose_name='Tanggungan')
    slug = models.SlugField(default="", null=False, db_index=True, unique=True)

    def save(self, *args, **kwargs):
        self.slug = slugify(self.name)
        super().save(*args, **kwargs)

    def get_absolute_url(self):
        return reverse('customer_detail', args=[self.slug])
```

## Bantuan Model
```python
from django.db import models
from App_Customer.models import Customer


class Bantuan(models.Model):
    BANTUAN_TYPES = (
        ('None', 'None'),
        ('Bina Baru Rumah', 'Bina Baru Rumah'),
        ('Baik Pulih Rumah', 'Baik Pulih Rumah'),
        ('Bantuan Bulanan', 'Bantuan Bulanan'),
        ('Bakul Makanan', 'Bakul Makanan'),
    )

    customer = models.ForeignKey(Customer, on_delete=models.CASCADE)
    date = models.DateField(verbose_name=('Tarikh Keyin'), auto_now=True)
    bantuan_types = models.CharField(max_length=20, choices=BANTUAN_TYPES, verbose_name='Jenis Bantuan')
    reason = models.CharField(max_length=100, verbose_name='Sebab Memohon', blank=False)
    status = models.CharField(max_length=100, verbose_name='Status')
    note = models.TextField(default="", verbose_name='Nota')
```

## References
1. https://docs.djangoproject.com/en/3.2/topics/db/examples/one_to_one/
2. https://docs.djangoproject.com/en/3.2/topics/db/examples/many_to_one/
3. https://docs.djangoproject.com/en/3.2/topics/db/examples/many_to_many/