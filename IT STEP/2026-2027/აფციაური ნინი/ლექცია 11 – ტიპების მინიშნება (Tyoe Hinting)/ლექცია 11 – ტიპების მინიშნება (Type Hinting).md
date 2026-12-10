
## Type Hinting

python არის დინამიური ტიპის ალგორითმული ენა.

ცვლადების გამოცხადებისას წინასწარ არ სჭირდება ტიპის მითითება, მნიშვნელობის მიხედვით ღებულობს ტიპს.

სხვა ენები (`C`,` C++`, `C#`, `Java`, `...`) წარმოიადგენენ სტატიკური ტიპის ენებს. მათ წინასწარ უნდა მივუთითოთ თუ რა ტიპის მონაცმებს ინახავენ.

პროგრამის მსვლელობისას ცვლადში ვერ ჩავწერთ სხვა ტიპის მონაცემს. მაგ.: 

```
int x = 15

x = 2.5  # გამოიწვევს შეცდომას
```

პითონში გვაქვს ტიპების მინიშნებები. ეს არ ნიშნავს რომ ცვლადი აუცილებლად მუდმივად მხოლოდ მინიშნებული ტიპის უნდა იყოს. ჩვეულებისამებრ შეგვიძლია შევინახოთ ჯერ მთელი, შემდეგ სია, სტრიქონი და ა.შ.

მინიშნებები (`hint`) პროგრამისტებისთვისაა გათვალისწინებული. იგულისხმება ესა თუ ის ტიპი, თუმცა, როგორც ცოტა ხნის წინ აღვნიშნეთ, შეიძლება სხვა ტიპის მნიშვნელობა მივანიჭოთ.

მინიშნებებისას `vs code` და არა მარტო ის, გვეხმარება შესაბამისი მეთოდების წვდომაში (წერტილის დასმის შემდეგ გამონათდება მეთოდები, ატრიბუტები, კლასები, ...)

```python
score: int = 25
name: str = "Nana"
price: float = 2.58
is_active: bool = True
```

`main.py`
```python
# ტიპების მინიშნება – Type Hint

# age ცვლადს დავუწეროთ წერტილი და დავინახავთ შესაბამის მეთოდებს, კლასებს, ...
# age.

age: int = 25
print(type(age))

age: int = "Hello"
print(type(age))

# age.    # int ტიპის მეთოდებს აჩვენებს

# age = "Hello"
# age.    # აქ სტრიქონის მეთოდებს დავინახავთ


name: str = "Mamuka"
# name.     # str მეთოდები ჩანს

name: str = 25    # ასე არ უნდა დავწეროთ
# name.           # str მეთოდები ჩანს
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
<class 'int'>
<class 'str'>

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

მინიშნებები კარგად ჩანს ფუნქციაში აღწერილი პარამეტრების გამოყენებისას.
ასეთი მიდგომა ხშირად გამოიყენება.

`main.py`
```python
def full_name(first_name: str, last_name: str):
  return first_name.capitalize() + ' ' + last_name.capitalize()



# ===================
f_name = full_name("John", "Doe")
print(f_name)
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
John Doe

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

`main.py`
```python
def full_name(first_name: str, last_name: str):
  return first_name + last_name



# ===================
f_name = full_name(10, 20)
print(f_name)
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
30

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

`main.py`
```python
def full_name(first_name, last_name):
  return first_name. + last_name    # vs code ვერ გვეხმარება და არ მიჩვენებს მეთოდებს...



# ===================
f_name = full_name(10, 20)
print(f_name)
```

---

ფუნქციის დასაბრუნებელი მნიშვნელობის მინიშნებაც შეგვიძლია მივუთითოთ.

`main.py`
```python
# ფუნქციის დასაბრუნებელი მნიშვნელობის მინიშნებაც შეგვიძლია მივუთითოთ.

def full_name(first_name: str, last_name: str) -> str:
  return first_name.capitalize() + ' ' + last_name.capitalize()



# ===================
f_name = full_name('Teona', 'Todua')
print(f_name)
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
Teona Todua

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

**ახლა განვიხილო კოლექციები...

`main.py`
```python
# ახლა განვიხილო კოლექციები...

# სია

scores: list = ["Hello", 17, 24, 2.89]
print(type(scores), "\n")

# შეცდომა არ აღივრება, თუმცა ასეთი ჩანაწერი არ არის მიღებული 
scores: list[int] = ["Hello", 17, 24, 2.89]

# ასეთი მიდგომა ჯობია
scores: list[int] = [17, 24, 54, 9]
print(scores)
print(type(scores), "\n")
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
<class 'list'> 

[17, 24, 54, 9]
<class 'list'> 


User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

`main.py`
```python
# ლექსიკონი

student: dict = {
  'name': 'John',
  'age': 20
}

print(student)
print(type(student), "\n")



# ----------------
# key - გასაგებია რომ 99% სტრიქონია
# value – პრობლემაა, რადგან ტიპი არაერთგვაროვანია
# ცოტა ხანბში მივხედავთ საკითხს

student: dict[str, str] = {
  'name': 'John',
  'age': '20'
}

print(student)
print(type(student), "\n")
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
{'name': 'John', 'age': 20}
<class 'dict'> 

{'name': 'John', 'age': '20'}
<class 'dict'> 


User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 

```

---

კორტეჟის შემთხვევაში

`main.py`
```python
# კორტეჟი

nums = (17, 12, 31, 46)
print(nums)
print(type(nums), "\n")


# ------------------
nums: tuple[int, int, int, int] = (17, 12, 31, 46)
print(nums)
print(type(nums), "\n")

# შეცდომა არც ამ შემთხვევაში აღიძვრება nums: tuple[int] = (17, 12, 31, 46)
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py 
(17, 12, 31, 46)
<class 'tuple'> 

(17, 12, 31, 46)
<class 'tuple'>

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

**არასავალდებულო (Optional) და None

`main.py`
```python
# არასავალდებულო (Optional) და None

name: str | None = None
age: int | None = 15

print(name)
print(type(name), "\n")

print(age)
print(type(age))
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py
None
<class 'NoneType'> 

15
<class 'int'>

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

**NoneType ობიექტებთან უსაფრთხო მიდგომა – Safe Handling of None

`main.py`
```python
# NoneType ობიექტებთან უსაფრთხო მიდგომა – Safe Handling of None

def find_first_even(numbers: list[int]) -> int | None:
  for n in numbers:
    if n % 2 == 0:
      return n

  return None

  # return next((n for n in numbers if n % 2 == 0), None)



# =================
result = find_first_even([29, 37, 3, 89])

# print(result)

print("No even number found" if result is None else f"First even: {result}")
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py
No even number found

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

**Any

`main.py`
```python
# Any

from typing import Any

first_name: Any = 'Givi'
first_name: Any = []

print(first_name)
print(type(first_name))
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py main.py
[]
<class 'list'>

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

**მოდული mypy

ტიპების მინიშნების დროს შეგვიძლია მარტივად და სწრაფად აღმოვაჩინოთ შეცომები (`bug`). ამისთვის mypy მოდულის დაინსტალირებაა საჭირო.

გავხნათ ტერმინალი და ავკრიფოთ ბრძანება:

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py -m pip install mypy
```

---

`main.py`
```python
# mypy

nums: tuple[int, int, int] = (1, 2, 3, 4)
print(nums)
print(type(nums))
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py -m mypy main.py 
main.py:207: error: Incompatible types in assignment (expression has type "tuple[int, int, int, int]", variable has type "tuple[int, int, int]")  [assignment]
Found 1 error in 1 file (checked 1 source file)

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 

```

---

`main.py`
```python
nums: tuple[int, int, int, int] = (1, 2, 3, 4)
print(nums)
print(type(nums))
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py -m mypy main.py 
Success: no issues found in 1 source file

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

`main.py`
```python
student: dict[str, str | int] = {
  'name': 'John',
  'age': 20
}

print(student)
print(type(student), "\n")
```

`Output`
```
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ py -m mypy main.py 
Success: no issues found in 1 source file

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 11 – ტიპების მინიშნება (Type Hinting) (main)
$ 
```

---

`Output`
```
# კონკრეტული ფაილი
py -m mypy main.py

# მიმდინარე დირექტორია და ქვე-დირექტორიები
py -m mypy .
# სადაც `my_package` არის Python პაკეტის სახელი (საქაღალდე, რომელსაც ჩვეულებრივ `__init__.py` აქვს).

# პაკეტის სახელისთვის (package) და არა დირექტორიისთვის
py -m mypy -p my_package

# მთელი პროექტი mypy.ini / pyproject.toml-ის კონფიგურაციით
py -m mypy
```

---

## Test

1. ***რას დაბეჭდავს `print(type(5 / 2))` პითონში?
	* ***`float`
	
2. ***რომელი ცვლადის სახელს ვერ გამოვიყენებთ პითონში? `user_name, total, 2nd_user, user2`
	* ****2nd_user
	
3. ***რას დააბრუნებს გამოსახულება `10 // 3`?


4. ***რას დაბეჭდავს კოდი: `boll('')`?


5. ***რას დაბეჭდავს `list(range(1, 5))`?


6. ***რას აკეთებს `break` ციკლის შიგნით?


7. ***რას დაბეჭდავს `text = "Python" -> print(text[-2])`?


8. ***როგორ შევაბრუნოთ ტექსტი `s = "Hello"`?


9. ***რას აკეთებს `my_list.append([1, 2])` მეთოდი?


10. ***რა შედეგს დაგვიბრუნებს მოცემული კოდი?






`main.py`
```python


https://create.kahoot.it/details/b91d3c51-cff5-40c5-bffb-6368f914c1e2

07090721


print(bool(''))


``` 

`Output`
```

```

---

