
## შესავალი

- პროექტის განხილვა

* პროექტის საქაღალდის შექმნა django-base-guide/shop

* ვირტუალური გარემოს დაყენება

* ჯანგოს დაყენება
	*`pip install django pillow`

* ჯანგოს კონფიგურაციის საქაღალდის შექმნა 
	*`django-admin startproject conf .`
	`pip freeze > requiremets.txt`

*  `manage.py`, `conf/settings.py` და `conf/urls.py` ფაილების განხილვა

* პროექტის `github`-ზე ატვირთვა
---
შაბლონების, ილუსტრაციებისა და ტექსტის საქაღალდეები პროექტში შემდგომი გამოყენებისთვის:

![[Pasted image 20261110222854.png]]
 
 ---

### პროექტის github-ზე ატვირთვა

`https://desktop.github.com/download/` ვებ-გვერდიდან ჩამოვტვირთოთ და დავაინსტალიროთ `GitHub Desktop` აპლიკაცია.

![[Pasted image 20261110223331.png]]

---

`GitHub Desktop`-ზე ჩვენი პროექტი დავკლონოთ.
	*`Add -> Add existing repository`

![[Pasted image 20261110223541.png]]

![[Pasted image 20261110223639.png]]

_როგორც ჩანს, ეს დირექტორია არ არის `Git`-ის რეპოზიტპორია.`
_გსურთ შექმნათ რეპოზიტორია აქ?_

დავაწკაპუნოთ `create a repository` ბმულს.

![[Pasted image 20261110223920.png]]

დავაწკაპუნოთ `create a repository` ბმულს.

![[Pasted image 20261110224006.png]]

შემდეგ `GitHub Desktop`-ის მარჯვენა ჩანართში ვაჭერთ `Publish repository` ღილაკს და `git`-ზე შეიქმნება რეპოზიტორია.

---

პროექტის საქაღალდეში იქმნება სხვადასხვა საქაღალდეები და ფაილები, რომლთა `github`-ზე ატვირთვა არ არის აუცილებელი – „არ დანაგვიანდეს“ პროექტი.

მაგალითად კეშ-ფაილები, ვიდეოები, სურათები და ა.შ.

მოგეხსებათ გიტი ინტერნეტშია მოთავსებული დად დიდი ფაილების ატვირთვა ძალიან უჭირს და უმრავლეს შემთხვევაში არც ატვირთავს...

ამისთვის გვჭირდება ხელით შევქმნათ `.gitignore` ფაილი და ჩავწეროთ ის საქაღალდეები და ფაილები რომელთა ატვირთვაც არ გვინდა.

პროექტის მთავარ საქაღალდეში, ჩვენს შემთხვევაში `shop`, შევქმნათ `.gitignore` და ჩავწეროთ შემდეგი:

_`shop/.gitignore`_

```python
venv/
.venv/
.pylintrc
__pycache__/

.vscode
.idea
.env

# db.sqlite3
# media/
```

---

### `github`-ის შემდგომ

* გავუშვათ სერვერი 
	_`py manage.py runserver`_

* პირველადი მიგრაცია
	_`py manage.py migrate`_

* შევქმნათ `main` აპლიკაცია 
	_`py manage.py startapp main`_

* `main` აპლიკაცია დავარეგისტრიროთ `conf/settings.py` ფაილში

![[Pasted image 20261110225204.png]]

---

მოვაწესრიგოთ მარშრუტები...

_`conf/urls.py`_

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
  path('admin/', admin.site.urls),
  path('', include('main.urls', namespace='main')),
]



# 127.0.0.1:8000/admin/

# 127.0.0.1:8000/

```

---

  _`main/urls.py`_

```python
from django.urls import path

app_name = 'main'

urlpatterns = [

]

  

# 127.0.0.1:8000/

```

---

## მოდელები – `models`

_`main/models.py`_
  
```python
from django.db import models


class Category(models.Model):
  name = models.CharField(max_length=100, db_index=True)
  slug = models.SlugField(max_length=100, unique=True)
  

  class Meta:
    ordering = ('name',)
    verbose_name = 'კატეგორია'
    verbose_name_plural = 'კატეგორიები'


  def __str__(self):
    return self.name


class Product(models.Model):
  category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name='products')
  name = models.CharField(max_length=100, db_index=True)
  slug = models.SlugField(max_length=100, unique=True)
  description = models.TextField(blank=True)
  image = models.ImageField(upload_to='products/%Y/%m/%d', blank=True)
  price = models.DecimalField(max_digits=10, decimal_places=2)
  available = models.BooleanField(default=True)
  created = models.DateTimeField(auto_now_add=True)
  updated = models.DateTimeField(auto_now=True)
  
  
  class Meta:
	  ordering = ('name',)
    verbose_name = 'პროდუქტი'
    verbose_name_plural = 'პროდუქტები'


  def __str__(self):
    return self.name
```

---

გავაკეთოთ მიგრაციები:

![[Pasted image 20261111000659.png]]

---

დავარეგისტრიროთ ახალდშექმნილი მოდელები:

_`main/admin.py`_

```python
from django.contrib import admin

from . models import Category, Product

@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):$$
  ...


@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
  ...
```

---

შევქმნათ სუპერმომხმარებელი და შევიდეთ ადმინ-პანელში:

![[Pasted image 20261111001403.png]]

![[Pasted image 20261111001432.png]]

![[Pasted image 20261111001521.png]]

---

ადმინ-პანელის გამრავალფეროვნებისთვის შესაბამის კლასებში ჩავამატოთ ატრიბუტები:

_`main/admin.py`_

```python

from django.contrib import admin

from . models import Category, Product


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
  list_display = ('name', 'slug')
  prepopulated_fields = {'slug': ('name',)}


@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
  list_display = ('name', 'category', 'price', 'available', 'created', 'updated')
  list_filter = ('available', 'created', 'updated', 'category')
  list_editable = ('price', 'available')
  prepopulated_fields = {'slug': ('name',)}

```

---

შევქმნათ კატეგორიები (ვისარგებლოთ `__text__/shop` საქაღალდის შიგთავსით, რომელიც წარმოადგენს კატეგორიების ჩამონათვალს):

![[Pasted image 20261111001629.png]]

---

შევქმნათ პროდუქტები (იხ. `__IMAGES__` და `__TEXT__` საქაღალდეები)

![[Pasted image 20261111002442.png]]

---

