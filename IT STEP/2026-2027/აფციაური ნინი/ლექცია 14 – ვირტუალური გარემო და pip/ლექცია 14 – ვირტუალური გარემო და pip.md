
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

სულ სხვა შემთხვევა გვაქვს `while` ციკლთან მიმართერბაში. აქ იტერატორი და `next()` ფუნქცია არ გვაქვს.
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

თუ ლექსიკონის მნიშვნელობა `dict_values` გვინდა, მაშინ მოვიქცეთ ასე:

`main.py`
```python

```

`Output`
```

```

---









`main.py`
```python

```

`Output`
```

```

---

