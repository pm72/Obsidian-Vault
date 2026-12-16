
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

`Output`
```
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

ჩვენს მთავარ საქაღალდეს (`ლექცია 14 – ვირტუალური გარემო და pip`) გადავარქვათ სახელი `lesson_14`. ასევე აქვე შევქმნათ ახალი ფაილი `__init__.py`. ამით პითონი `lesson_14` დირექტორიას აღიქვამს პაკეტად – `packgage`.

პითონი პაკეტებთან უპრობლემოდ მუშაობს.

`django` ფრეიმვორკი ფაილური სისტემის შემნისას დირექტორიებს იყენებს პაკეტებად.

`module_one.py` ფაილში ფუნქციის იმპორტის მეორე ვარიანტიც განვიხილოთ:

`module_one.py`
```python
from module_two import add

sum_numbers = add(5, 7)

print(sum_numbers)
```

`Output`
```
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

`Output`
```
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

`Output`
```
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

div_num = divide(18, 5)
print(div_num)
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ py -m test_dir.main
3.6

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027 (main)
$ 
```

---









`main.py`
```python

```

`Output`
```

```

---

