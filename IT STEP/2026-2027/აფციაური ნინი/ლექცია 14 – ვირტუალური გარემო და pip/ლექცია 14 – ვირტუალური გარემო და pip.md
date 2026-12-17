## წინა ლექციის მასალის გამეორება

* ***რატომ ვიყენებთ გენერატორებს?

* ***რას არ აგენერირებს ერთიანად?
	* ***მთლიან მნიშვნელობას, კონკრეტულ მომენტში (`run time`) რასაც მოვთხოვ იმას დამიგენერირებს

გენერატორი არის ჩვეულებრივი ფუნქცია, სადაც მნიშვნელობის დასაბრუნებლად `return`-ის მაგივრად ვიყენებთ `yield`-ს. ეს ოპერატორი აბრუნებს მნიშვნელობას და აპაუზებს ფუქცია-გენერატორის შესრულებას. სანამ კიდევ არ გამოვიძახებთ გენერატორს `next()` ფუნქციით ან `for` ციკლს არ გადავატარებ, იგი გაჩერებულია და არანაირ მოქმედებას ასრულებს.

---

მოდით, გავიხსენოთ იტერატორი...

`main.py`
```python
# წინა ლექციის მასალის გამეორება

# იტერატორი

nums = [17, 54, 21, 2, 65, 14, 28]
iter_nums = iter(nums)

print(next(iter_nums))
print(next(iter_nums))

print(iter_nums)
print(*iter_nums)
print(*iter_nums)
print(list(iter_nums), "\n")

print(next(iter_nums))
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
17
54
<list_iterator object at 0x000002664305C8E0>
21 2 65 14 28

[]

Traceback (most recent call last):
  File "C:\Users\AD1tbilisi199\Desktop\__lesson__\__PP-2027__\ლექცია 14 – ვირტუალური გარემო და pip\main.py", line 16, in <module>
    print(next(iter_nums))
          ~~~~^^^^^^^^^^^
StopIteration

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

ამ ნაბიჯებს (`iter()`, `next()`) `for` ციკლი ავტომატურად იყენაბს, `next()`-ით კოლექციიდან სათითაოდ იღებს თითოეულ ელემენტს და როცა მიაღწევს ბოლო ელემნტს, ციკლი ჩერდება, `next()` ფუნქცია აღარ სრულდება და, შესაბამისად `StopIteration` გამონაკლისიც აღარ აღიძვრება.

`main.py`
```python
nums = [17, 54, 21, 2, 65, 14, 28]

for item in nums:
  print(item)
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
17
54
21
2
65
14
28

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

ვნახოთ გენერატორის შემთხვევა...

`main.py`
```python
# გენერატორი

def countdown(n):
  print("Starting countdown ... ")
  
  while n > 0:
    yield n # Pause here, return n

    n -= 1
    
    yield ''
```

* ***`yield`-ის შემდეგ შემცირდება `n`-ის მნიშვნელობა? და როდის შემცირდება?
	* ***პირველი გამოძახებისას გაჩედევა `yield`-თან
	* ***შემდეგ `necxt()`-ს გამოვიძახებთ და გააგრძელებს მუშაობას და კვ;ავ გაჩერდება `yield`-თან 

`main.py`
```python
# გენერატორი

def countdown(n):
  print("Starting countdown ... ")

  while n > 0:
    yield n # Pause here, return n

    n -= 1
    
    yield ''


# =====================
func = countdown(5)

next(func)              # print("Starting countdown ...")   n = 5

print(next(func))       # n = 4    print('')
print(next(func))       # print(4)
print(next(func))       # n = 3   print('')
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
Starting countdown ... 

4


AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

განფუთვასა და`for` ციკლში ეს პროცესები ავტომატურად მიმდინარებს.

`main.py`
```python
def countdown(n):
  print("Starting countdown ... ")

  while n > 0:
    yield n # Pause here, return n

    n -= 1
    
    yield ''


# =====================
func = countdown(5)

print(*func, "\n")

for item in func:
  print(item)

print(list(func))
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
Starting countdown ... 
5  4  3  2  1  

[]

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

ახლა  გენერატორი ცვლადში არ შევინახოთ, პირდაპირ გადავცეთ განფუთვას, შემდეგ `for`-ს.
ორივე შემთხვევაში გენერატორის მთლიანი მნიშვნელობა დაიბეჭდება, რადგან განფუთვაშიც და ციკლშიც ცხადად ვიძახებთ გენერატორს. 

`main.py`
```python
def countdown(n):
  print("Starting countdown ... ")

  while n > 0:
    yield n # Pause here, return n

    n -= 1
    
    yield ''


# =====================
print(*countdown(5), "\n")

for item in countdown(5):
  print(item)
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
Starting countdown ... 
5  4  3  2  1  

Starting countdown ... 
5

4

3

2

1


AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

სულ სხვა შემთხვევა გვაქვს `while` ციკლთან მიმართებაში. აქ იტერატორი და `next()` ფუნქცია არ გვაქვს.
სამაგიეროდ გვაქვს ინდექსები და კოლექციის ელემენტებს ვწვდებით შესაბამისი ინდექსით.

`main.py`
```python
# სულ სხვა შემთხვევა გვაქვს `while` ციკლთან მიმართერბაში. აქ იტერატორი და next() ფუნქცია არ გვაქვს.
# სამაგიეროდ გვაქვს ინდექსები და კოლექციის ელემენტებს ვწვდებით შესაბამისი ინდექსით.

nums = [17, 54, 21, 2, 65, 14, 28]

i = 0

while i < len(nums):
  print(nums[i])

  i += 1
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
17
54
21
2
65
14
28

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

გენერატორში `yield` ოპერატორს შეუძლია როგორც მნიშვნელობის დაბრუნება, ასევე მიღებაც.
ამას აკეთებს გენერატორის `.send()` მეთოდი.

`main.py`
```python
# .send()

def accumulator():
  total = 0

  while True:
    value = yield total
    
    if value is not None:
      total += value


# ===========
acc = accumulator()

next(acc)

print(acc.send(10))
print(acc.send(5))
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
10
15

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

`yield from` ოპერატორი გამოიყენება სხვა გენერატორიდან მნიშვნელობის დასაბრუნებლად

**მაგალითი:**
მოცემულია სია სხვადასხვა მონაცემებით, შესაძლებელია ჩადგმული სიები, ლექსიკონები, სეტები...
ჩვენი ამოცანაა მივიღოთ ერთგანზომილებიანი სია.

`main.py`
```python
# yield from

from typing import Any

def flatten(a: list):
  for item in a:
    # if isinstance (item, (list, set, dict)):
    # if type(item) == list or type(item) == set or type(item) == dict:
    # if any((type(item) == list, type(item) == set, type(item) == dict)):
    if type(item) in (list, set, dict):
      yield from flatten(item)
    else:
      yield item


# ====================
arr = [1, 2, "hello", [56, 21, {22, 78}, [1.56], 78], 0, .26, [True, 0, False, 1, {'title': 'The wolf'}]]

```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
1 2 hello 56 21 78 22 1.56 78 0 0.26 True 0 False 1 title

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

თუ ლექსიკონის მნიშვნელობა `dict_values()` გვინდა, მაშინ მოვიქცეთ ასე:

`main.py`
```python
# თუ ლექსიკონის მნიშვნელობა dict_values()`გვინდა, მაშინ მოვიქცეთ ასე:

def flatten(a: list):
  for item in a:
    if type(item) in (list, set):
      yield from flatten(item)
    else:
      yield item


# ====================
arr = [1, 2, "hello", [56, 21, {22, 78}, [1.56], 78], 0, .26, [True, 0, False, 1, {'title': 'The wolf'}]]

arr = list(flatten(arr))
print(arr, "\n")

for item in arr:
  if type(item) == dict:
    i = arr.index(item)
    del arr[i]

    arr.insert(i, *item.values())       # items.valeus() = dict_values(['The wolf'])

print(arr)
```

bash
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
[1, 2, 'hello', 56, 21, 78, 22, 1.56, 78, 0, 0.26, True, 0, False, 1, {'title': 'The wolf'}] 

[1, 2, 'hello', 56, 21, 78, 22, 1.56, 78, 0, 0.26, True, 0, False, 1, 'The wolf']

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

**Generator Expressions

`main.py`
```python
# Generator Expressions

import sys

squares_list = [x ** 2 for x in range(1_000)]
squares_gen = (x ** 2 for x in range(1_000))

print(sys.getsizeof(squares_list), "bytes")
print(sys.getsizeof(squares_gen), "bytes")
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py main.py 
8856 bytes
208 bytes

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

* ***რა შემთხვევაში ჯობია სიის გამოყენება
	* ***სიის ყველა ელკემენტზე წვდომისას
	* ***მცირე მონაცემებისთვის სიის ჩართულობა ცოტათი სწარაფია
	* ***დიდ მონაცემებზე მუშაობისას გენერატორის გამოსახულობა უფრო ეფექტური და სწრაფია
	* ***გენერატორით მეხსიერებას ვზოგავთ

---

## Python-ის პაკეტები, ვირტუალური გარემოები და დამოკიდებულებების მართვა

### პაკეტები და მოდულები

შევქმნათ პითონის ორი ფაილი: `module_one.py` და `module_two.py`

პითონის დაინსტალირებისას ინტერპრეტერს მოყვება სხვადასხვა მოდულები (პითონის ფაილები), რომლებიც შემოგვაქვს ჩვენს მოდულში `import` ბრძანებით:

`import sys`
`from time import time, sleep`

თუმცა, რიგ შემთხვევებში დრო და დრო გვიწევს ტერმინალიდან დამატებითი მოდულების, პაკეტების დაინსტალირება. ამას აკეთებს `pip` უტილიტა (პითონის ინსტალაციისას ყენდება).

როგორც წესი, კოდი ნაწილდება სხვადასხვა ფაილებში. კონკრეტული მოდული კონკრეტულ ლოგიკას უნდა აღწერდეს.

ასეთი მიდგომა ძალინ ჰგავს ფუნქციონალურ პროგრამირებას.
პატარ-პატარა ლოგიკები განაწილებულია ფუნქციებში, რომლებიც აბრუნებენ რაღაც მნიშვნელობებს, ჩვენს ფაილში გამოვიძახებთ ფუნქციებს და ვიყენებთ დაბრუნებულ მნიშვნელობებს.

ფუნქციები შესაძლებელი სხვადასხვა მოდულებში იყოს დაწერილი. მოდულები გაერთიანებილი იყოს პაკეტებში.

ჩვენ დაგვჭირდება ამ პაკეტის ტერმინალიდან დაინსტალირება და შემდეგ შესაბამისი მოდულებიდან ფუნქციების, კლასების, ცვლადების, კონსტანტების იმპორტირება.

გარდა ჩაშენებული, დაინსტალირებული მოდელების იმპორტისა შეგვიძლია საკუთარი მოდულები (ბიბლიოთეკა) შევქმნათ, აღვწეროთ ფუნქციები, კლასები, სხვადასხვა ობიექტები და კონკრეტულ ფაილში გამოვიყენოთ – დავაიმპორტოთ.

`module_two.py`
```python
def add(a, b):
  '''Adds two numbers'''

  return a + b
```

`module_one.py`
```python
import module_two

sum_numbers = module_two.add(5, 7)

print(sum_numbers)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py module_one.py 
12

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

როცა მოდულები ერთ საქაღალდეში არიან მოთავსებული პითონის ობიექტების იმპორტი საკამოდ მარტივად ხდება.

`Python`-ში გვაქვს პაკეტების (`Packages`) ცნება. ისინი დირექტორიებია თავიანთი სპეციფიკებით.

აქამდე, ლექციების საქაღალდეები (დირექტორიები) რომ შევქმენით სატანდარტული დირექტორიებია.
პითონი სდაშუალებას გვაძლევს დირექტორიები პაკეტებად გარდავქმნათ.

პაკეტის შექმნისთვის გარკვეული წესი უნდა დავიცვათ:
1. პაკეტი უნდა შედგებოდეს ლათინური დაბალი რეგისტრის ასოებისგან
2. დასაშვებია ქვედა ტირე, ციფრები

**ჩვენს მთავარ საქაღალდეს (`ლექცია 14 – ვირტუალური გარემო და pip`) გადავარქვათ სახელი `lesson_14`. ასევე აქვე შევქმნათ ახალი ფაილი `__init__.py`. ამით პითონი `lesson_14` დირექტორიას აღიქვამს პაკეტად – `packgage`.

პითონი პაკეტებთან უპრობლემოდ მუშაობს.

`django` ფრეიმვორკი ფაილური სისტემის შემნისას დირექტორიებს იყენებს პაკეტებად.

`module_one.py` ფაილში ფუნქციის იმპორტის მეორე ვარიანტიც განვიხილოთ:

`module_one.py`
```python
from module_two import add

sum_numbers = add(5, 7)

print(sum_numbers)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/lesson_14 (main)
$ py module_one.py 
12

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/lesson_14 (main)
$ 
```

---

შესაძლებელია ფარდობითი იმპორტის გამოყენებაც `Relative Import`:

`module_one.py`
```python
# Relative Import

from . module_two import add

sum_numbers = add(5, 7)
print(sum_numbers)


# from . import module_two

# sum_numbers = module_two.add(5, 7)
# print(sum_numbers)
```

პროგრამამ სწორად რომ იმუშაოს საჭიორია ტერმინალში გადავიდეთ ერთი დირექტორიით ზევით (უკან)  

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/lesson_14 (main)
$ cd ..

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ py -m lesson_14.module_one
12

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ 

```

---

მოდით, `module_two.py` ფაილში ახალი ფუნქცია `divide(a, b)`  დავწეროთ და დავაიმპორტოთ `__init__.py` ფაილში.

ამით ჩვენ ვეუბნებით პითონს, რომ `lesson_14` პაკეტის ფარგლებში ნებისმიერ მოდულში შემიძლია `divide()` ფუნქციის გამოყენება, საჭიროა მხოლოდ იმპორტირება. მიმდინარე პაკეტში ფუნქცია ხდება გლობალური. 

`module_two.py`
```python
def add(a, b):
  '''Adds two numbers'''

  return a + b


def divide(a, b):
  '''Divides two numbers'''

  return a / b
```

`__init__.py`
```python
from . module_two import divide
```

`module_one.py`
```python
from . module_two import add
from . import divide

sum_numbers = add(5, 7)
print(sum_numbers)

div_numbers = divide(10, 5)
print(div_numbers)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ py -m lesson_14.module_one
12
2.0

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ 
```

---

შევქმნათ ახალი პაკეტი `test_dir` ჩვენი პაკეტის `lesson_14` გარეთ.
`test_dir` პაკეეტში მოვათავსოთ ორი ფაილი: `__init__.py`, `main.py`
`test_dir.main.py` ფაილში დავაიმპორტოთ `lesson_14` პაკეტის `module_two`-ს ფუნქციები.
სხვა სიტყვებით რომ ვთქვათ, ვაკავშირებ სხვადასხვა პაკეტებს.

`test_dir/main.py`
```python
from lesson_14.module_two import divide

div_nums = divide(18, 5)
print(div_nums)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ py -m test_dir.main
3.6

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ 
```

---

### პაკეტებისა და მოდულების ინსტალაცია

[PyPI · The Python Package Index](https://pypi.org/) ვებ-გვერდიდან შეგვიძლია მოვძებნოთ პითონის პაკეტები და დავაინსტალიროთ.

მოვძებნოთ `Faker` პაკეტი და დავაინსტალიროთ. გავხსნათ ტერმინალი და ავკრიფოთ  ბრძანება:

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ $ py -m pip list

```

დავინახავთ დაინსტალირებულ პაკეტებს. თუ ჩამონათვალში არ არის `Faker` პაკეტი მაშინ ახალი ბრძანება დავწეროთ ან დავაკოპიროთ რასაც ვებ-გვერდზე ვხედავთ და ტერმინალში ჩავსავთ.

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ $ py -m pip install Faker

```

პაკეტი დაინსტალირდება.

ამ მოდულში გვაქვს ყალბი მონაცემები და ჩვენი პროექტების გატესტვისთვის გამოგვადგება.

`lesson14/module_one.py`
```python
import faker

fake = faker.Faker()

print(fake.first_name())
print(fake.last_name())
print(fake.address())
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m lesson_14.module_one
Tammy
Jackson
759 Brent Crossroad Suite 502
East Anna, MS 28780

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

შესაძლებელია პირდაპირ კლასის იმპორტი

`lesson14/module_one.py`
```python
from faker import Faker

fake = Faker()

print(fake.first_name())
print(fake.last_name())
print(fake.address())
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m lesson_14.module_one
Sean
Montgomery
44897 Morgan Course
Lake Stevenbury, PA 93772

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

### ვირტუალური გარემო

პითონში გვაქვს გლობალური და ლოკალური (ვირტუალური) გარემო.

ტერმინალში ავკრიფოთ ბრძანება: `which py`, `which python` 

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ which py
/c/WINDOWS/py

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ which python
/c/Python313/python

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

პითონი და მისი ყველა პაკეტი თუ მოდული გლობალურ გარემოშია დაინსტალირებული. ისინი ყველა პროექტში არის ხელმისაწვდომი მჭირდება თუ არა. ეს მაინც და მაინც კარგი მიდგომა არაა.

ჯობია, თითოეული პროექტისთვის შევქმნათ ლოკალური, ვირტუალური გარემო და იქ დავაინსტალიროთ საჭირო მოდულები და პაკეტები. სხვა პროექტისთვის ასევე სხვა პაკეტები გვექნება.

აქ შეიძლება ვერსიებიც იყოს განსხვავებული. პითონი ვერ იტანს ვერსიების სხვაობას. ერთი და იგივე მოდულის სხვადასხვა ვერსიები შეიძლება სხვანაირად მუშაობდეს, არ იყვნენ თავსებადნი. ამიტომ ამჯობინებენ ვირტუალურ გარემოს.

მიღებულია პროექტის საქაღალდის შექმნისთანავე დავაყენოთ ვირტუალური გარემო და ამ გარემოში დავაინსტალიროთ საჭირო პაკეტები.

მომავალში შევძლებთ მთლიანი პროექტის თავისი პაკეტებიანად სხვა კომპიუტერში უმტკივნეულოდ გადატანას. ოპერაციული სისტემებსაც არ აქვს მნიშვნელობა. დავიწყეთ `Windows`-ში, გავაგრძელებთ `Linux`-ში, `MacOS`-ში.

ჩვენს პროექტში ვირტუალური გარემოს შექმნისთვის რამოდენიმე გზა გვაქვს:
1. ***ტ6ერმინალში ავკრიფოთ ბრძანება: `py -m venv .venv` ან `python -m venv .venv`
	* *დავათვალიეროთ .venv დირექტორია
	
	* *გავააქტიუროთ ვირტუალური გარემო ბრძანებით:
		* *`git bash` – `source .venv/Scripts/activate`
		* *`Power Shell` – `.\.venv\Scripts\activate`
		* *`Cmd` – `.venv\Scripts\activate`
		
		 *გამოჩნდება `(venv)`
		
	* *ვირტუალური გარემის დეაქტივაცია: `deactivate`

2. ***`vs code`-დან გავააქტიუროთ ვირტუალური გარემო

ტერმინალში გააქტიურებულ ვირტუალურ გარემოში ავკრიფოთ ბრძანება: `wich python` და დავინახავთ პითონის ინტერპრეტატორს გამშვებ გზას ვირტუალურ გარემოსთან ერთად.

`bash`
```bash
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ which python
/c/Users/AD1tbilisi199/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip/.venv/Scripts/python
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

ჩვენი ვირტუალური გარემო სუფთაა – პითონის გარდა არაფერია დაინსტალირებული.

ტერმინალიდან გავუშვათ `module_one.py` ფაილი და დავინახავთ შეცდომას: ვერ პოულობს `faker` მოდულს. ვერც იპოვის, რადგან `venv`-ში არ გვაქვს დაინსატალირებული.

`lecture_14/module_one.py`
```python
from faker import Faker

fake = Faker()

print(fake.first_name())
print(fake.last_name())
print(fake.address())
```

`bash`
```bash
$ py -m lesson_14.module_one
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "C:\Users\AD1tbilisi199\Desktop\__lesson__\__PP-2027__\ლექცია 14 – ვირტუალური გარემო და pip\lesson_14\module_one.py", line 57, in <module>
    from faker import Faker
ModuleNotFoundError: No module named 'faker'
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

`faker` მოდული დავაინსტალიროთ ჩვენს ლოკალურ გარემოში:

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip install faker
Collecting faker
  Downloading faker-40.69.0-py3-none-any.whl.metadata (16 kB)
Collecting tzdata (from faker)
  Downloading tzdata-2026.6-py2.py3-none-any.whl.metadata (1.4 kB)
Downloading faker-40.69.0-py3-none-any.whl (2.1 MB)
   ━━━━━━━━━━╺━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 0.5/2.1 MB 24.0 kB/s eta 0:01:05
WARNING: Connection interrupted while downloading.
WARNING: Attempting to resume incomplete download (524 kB/2.1 MB, attempt 1)
Resuming download faker-40.69.0-py3-none-any.whl (524 kB/2.1 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.1/2.1 MB 42.4 kB/s  0:00:41
Downloading tzdata-2026.6-py2.py3-none-any.whl (348 kB)
Installing collected packages: tzdata, faker
Successfully installed faker-40.69.0 tzdata-2026.6

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip list
Package Version
------- -------
Faker   40.69.0
pip     26.3.1
tzdata  2026.6

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

ახლა გავუშვათ ჩვენი ფაილი და ყველაფერი იმუშავებს:

`lesson_14/module_one.py`
```python
from faker import Faker

fake = Faker()

print(fake.first_name())
print(fake.last_name())
print(fake.address())




# ======================
print()
```

`bgash`
```bash
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m lesson_14.module_one
Andre
Armstrong
240 Cox Village
North Frances, CA 12718

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

მოდით `mypy`-იც დავაინსტალიროთ.

`bash`
```bash
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip install mypy
Collecting mypy
  Downloading mypy-2.5.0-cp313-cp313-win_amd64.whl.metadata (2.4 kB)
Collecting typing_extensions>=4.6.0 (from mypy)
  Using cached typing_extensions-4.16.0-py3-none-any.whl.metadata (3.3 kB)
Collecting mypy_extensions>=1.2.0 (from mypy)
  Using cached mypy_extensions-1.2.0-py3-none-any.whl.metadata (1.1 kB)
Collecting pathspec>=1.0.0 (from mypy)
  Using cached pathspec-1.1.1-py3-none-any.whl.metadata (14 kB)
Collecting librt>=0.17.0 (from mypy)
  Using cached librt-0.17.0-cp313-cp313-win_amd64.whl.metadata (1.4 kB)
Collecting ast-serialize<1.0.0,>=0.13.1 (from mypy)
  Using cached ast_serialize-0.13.1-cp39-abi3-win_amd64.whl.metadata (1.4 kB)
Downloading mypy-2.5.0-cp313-cp313-win_amd64.whl (11.8 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 11.8/11.8 MB 189.2 kB/s  0:02:11
Using cached ast_serialize-0.13.1-cp39-abi3-win_amd64.whl (1.2 MB)
Using cached librt-0.17.0-cp313-cp313-win_amd64.whl (139 kB)
Using cached mypy_extensions-1.2.0-py3-none-any.whl (5.1 kB)
Using cached pathspec-1.1.1-py3-none-any.whl (57 kB)
Using cached typing_extensions-4.16.0-py3-none-any.whl (45 kB)
Installing collected packages: typing_extensions, pathspec, mypy_extensions, ast-serialize, librt, mypy
Successfully installed ast-serialize-0.13.1 librt-0.17.0 mypy-2.5.0 mypy_extensions-1.2.0 pathspec-1.1.1 typing_extensions-4.16.0

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip list
Package           Version
----------------- -------
ast_serialize     0.13.1
Faker             40.69.0
librt             0.17.0
mypy              2.5.0
mypy_extensions   1.2.0
pathspec          1.1.1
pip               26.3.1
typing_extensions 4.16.0
tzdata            2026.6

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

სხვა კომპიუტერში, ოპერაცილ სისტემაზე გადასატანად დაგვჭირდება კიდევ ერთი ბრძანება: `py -m pip freeze`, რომელიც მხოლოდ პითონის დაინსტალირებულ პაკეტებს გვიჩვენებს. დაახლოებით იგივეა რაც `py -m pip list`

`bash`
```bash
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip freeze
ast_serialize==0.13.1
Faker==40.69.0
librt==0.17.0
mypy==2.5.0
mypy_extensions==1.2.0
pathspec==1.1.1
typing_extensions==4.16.0
tzdata==2026.6

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

მიღებული ჩანაწერი ჩავწეროთ ფაილში

`bash`
```bash
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip freeze > requirements.txt

(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 

```

პროექტის მთავარ საქაღალდეში გაჩნდება ფაილი `requirements.txt`.

ამ ფაილში პაკეტების ჩამონათვალია, რომელიც დამჭირდება სხვა კომპიუტერში ჩემი მთლიანი პროექტის ჩასაწერად.

ამავე პროექტში შევქმნათ სხვა ვირტუალური გარემო, მაგალითად `pm_venv`. ამ გარემოში არ გვექნება არანაირი პაკეტი. requirements.txt ფაილით დავაინსტალიროთ ყველა პაკეტი და მოდული, რაც `.venv` გარემოში გვაქვს. ვიქცევით ისე, თითქოს სხვა კომპიტერში ვართ და იქ გვინდა პროექტის გაშვება.

`bash`
```bash
(.venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ deactivate

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m venv .pm_venv

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ source .pm_venv/Scripts/activate

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip list
Package Version
------- -------
pip     25.2

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip freeze

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip install -r requirements.txt 
Collecting ast_serialize==0.13.1 (from -r requirements.txt (line 1))
  Using cached ast_serialize-0.13.1-cp39-abi3-win_amd64.whl.metadata (1.4 kB)
Collecting Faker==40.69.0 (from -r requirements.txt (line 2))
  Using cached faker-40.69.0-py3-none-any.whl.metadata (16 kB)
Collecting librt==0.17.0 (from -r requirements.txt (line 3))
  Using cached librt-0.17.0-cp313-cp313-win_amd64.whl.metadata (1.4 kB)
Collecting mypy==2.5.0 (from -r requirements.txt (line 4))
  Using cached mypy-2.5.0-cp313-cp313-win_amd64.whl.metadata (2.4 kB)
Collecting mypy_extensions==1.2.0 (from -r requirements.txt (line 5))
  Using cached mypy_extensions-1.2.0-py3-none-any.whl.metadata (1.1 kB)
Collecting pathspec==1.1.1 (from -r requirements.txt (line 6))
  Using cached pathspec-1.1.1-py3-none-any.whl.metadata (14 kB)
Collecting typing_extensions==4.16.0 (from -r requirements.txt (line 7))
  Using cached typing_extensions-4.16.0-py3-none-any.whl.metadata (3.3 kB)
Collecting tzdata==2026.6 (from -r requirements.txt (line 8))
  Using cached tzdata-2026.6-py2.py3-none-any.whl.metadata (1.4 kB)
Using cached ast_serialize-0.13.1-cp39-abi3-win_amd64.whl (1.2 MB)
Using cached faker-40.69.0-py3-none-any.whl (2.1 MB)
Using cached librt-0.17.0-cp313-cp313-win_amd64.whl (139 kB)
Using cached mypy-2.5.0-cp313-cp313-win_amd64.whl (11.8 MB)
Using cached mypy_extensions-1.2.0-py3-none-any.whl (5.1 kB)
Using cached pathspec-1.1.1-py3-none-any.whl (57 kB)
Using cached typing_extensions-4.16.0-py3-none-any.whl (45 kB)
Using cached tzdata-2026.6-py2.py3-none-any.whl (348 kB)
Installing collected packages: tzdata, typing_extensions, pathspec, mypy_extensions, ast_serialize, librt, Faker, mypy
Successfully installed Faker-40.69.0 ast_serialize-0.13.1 librt-0.17.0 mypy-2.5.0 mypy_extensions-1.2.0 pathspec-1.1.1 typing_extensions-4.16.0 tzdata-2026.6

[notice] A new release of pip is available: 25.2 -> 26.3.1
[notice] To update, run: python.exe -m pip install --upgrade pip


(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ python.exe -m pip install --upgrade pip
Requirement already satisfied: pip in c:\users\ad1tbilisi199\desktop\__lesson__\__pp-2027__\ლექცია 14 – ვირტუალური გარემო და pip\.pm_venv\lib\site-packages (25.2)
Collecting pip
  Using cached pip-26.3.1-py3-none-any.whl.metadata (4.6 kB)
Using cached pip-26.3.1-py3-none-any.whl (2.0 MB)
Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 25.2
    Uninstalling pip-25.2:
      Successfully uninstalled pip-25.2
Successfully installed pip-26.3.1

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip list
Package           Version
----------------- -------
ast_serialize     0.13.1
Faker             40.69.0
librt             0.17.0
mypy              2.5.0
mypy_extensions   1.2.0
pathspec          1.1.1
pip               26.3.1
typing_extensions 4.16.0
tzdata            2026.6

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m pip freeze
ast_serialize==0.13.1
Faker==40.69.0
librt==0.17.0
mypy==2.5.0
mypy_extensions==1.2.0
pathspec==1.1.1
typing_extensions==4.16.0
tzdata==2026.6

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

`bash`
```bash
(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ py -m lesson_14.module_one
Anna
Alexander
5241 Pacheco Forest Suite 033
Russellborough, MH 55571

(.pm_venv) 
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 14 – ვირტუალური გარემო და pip (main)
$ 
```

---

ყველაფრი მშვენივრად მუშაობს.

---

