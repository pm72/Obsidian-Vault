
### მრავლობითი მემკვიდრეობა – Multiple Inheritance

`main.py`
```python
# მრავლობითი მემკვიდრეობა – Multiple Inheritance

class Father:
  eye_color = "brown"


  def sing(self):
    print("Can sing")


class Mother:
  hair_color = "blonde"


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, name, age):
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c = Child("John", 23)

print(c.eye_color)
print(c.hair_color)

c.sing()
c.dance()
c.talk()
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
brown
blonde
Can sing
Can dance
Hi, my name is John and I am 23 years old

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 

```

---

მშობელ კლასებში ჩავწეროთ `__init__()` მეთოდი.
შვილობილ კლასის კონსტრუქტორში გადაცემულ ატრიბუტებთან გვაქვს განსხვავებული მიდგომა.

`main.py`
```python
class Father:
  def __init__(self, eye_color):
    self.eye_color = "brown"


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color):
    self.hair_color = 'blonde'


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, eye_color, hair_color, name, age):
    # super().__init__(eye_color, hair_color)

    Father.__init__(self, eye_color)
    Mother.__init__(self, hair_color)
    
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("green", "black", "John", 24)

print(c1.eye_color)
print(c1.hair_color)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
brown
blonde

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

მშობელ კლასების კონსტრუქტორში აღწერილი ობიექტის ატრიბუტები მაქვს ნაგულისხმევი: `eye_color = 'brown'` და `hair_color = 'blonde'`. ტერმინალში ამიტომაც ვხედავთ მშობელი კლასების ატრიბუტების შესაბამის მნიშვნელობებს.

შევცვალოთ მშობელი კლასის კონსტრუქტორებში გადაცემული ნაგულისხმები ატრიბუტები დასახელებულ `keyword` ატრიბუტებად.

`main.py`
```python
class Father:
  def __init__(self, eye_color='brown'):
    self.eye_color = eye_color


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color='blonde'):
    self.hair_color = hair_color


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, eye_color, hair_color, name, age):
    Father.__init__(self, eye_color)
    Mother.__init__(self, hair_color)
    
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("green", "black", "John", 24)

print(c1.eye_color)
print(c1.hair_color)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
green
black

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

`c1 = Child("green", "black", "John", 24)` 

შევცვალოთ

`c1 = Child("John", 24)`

შვილობილმა კლასმა მშობელი კლასების შესაბამისი ატრიბუტები აიღოს `brown` და `blonde`.

`main.py`
```python
# c1 = Child("green", "black", "John", 24) 

# შევცვალოთ

# c1 = Child("John", 24)

# შვილობილმა კლასმა მშობელი კლასების შესაბამისი ატრიბუტები აიღოს brown და blonde.

class Father:
  def __init__(self, eye_color='brown'):
    self.eye_color = eye_color


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color='blonde'):
    self.hair_color = hair_color


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, name, age, eye_color=None, hair_color=None):
    Father.__init__(self, eye_color) if eye_color is not None else Father.__init__(self)
    Mother.__init__(self, hair_color) if hair_color is not None else Mother.__init__(self)
    
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("John", 24, "green", "black")
print(c1.eye_color)
print(c1.hair_color, "\n")

c2 = Child("Ann", 21)
print(c2.eye_color)
print(c2.hair_color)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
green
black 

brown
blonde

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

ახლა გამოვიყენოთ კლასების იერარქია.

შევქმნათ `GrandFather` კლასი, რომელიც იქნება `Father` კლასის მშობელი, აღვწეროთ რაიმე მეთოდი და შვილობილ კლასში გამოვიყენოთ

`main.py`
```python
# ახლა გამოვიყენოთ კლასების იერარქია.

# შევქმნათ GrandFather კლასი, რომელიც იქნება Father კლასის მშობელი, აღვწეროთ რაიმე მეთოდი და შვილობილ კლასში გამოვიყენოთ

class GrandFather:
  def represent(self):
    print("represent")


class Father(GrandFather):
  def __init__(self, eye_color='brown'):
    self.eye_color = eye_color


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color='blonde'):
    self.hair_color = hair_color


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, name, age, eye_color=None, hair_color=None):
    Father.__init__(self, eye_color) if eye_color is not None else Father.__init__(self)
    Mother.__init__(self, hair_color) if hair_color is not None else Mother.__init__(self)
    
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("John", 24, "green", "black")
print(c1.eye_color)
print(c1.hair_color)
c1.represent()
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
green
black
represent

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

`Father` კლასში გადავწეროთ მშობელი `GrandFather` კლასის `represent` მეთოდი. 
შვილობილი კლასის ობიექტიდან გამოვიძახოთ `GrandFaser` კლასის `represent` მეთოდი

`main.py`
```python
class GrandFather:
  def represent(self):
    print("represent")


class Father(GrandFather):
  def __init__(self, eye_color='brown'):
    self.eye_color = eye_color


  def represent(self, x):
    return x ** 2


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color='blonde'):
    self.hair_color = hair_color


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, name, age, eye_color=None, hair_color=None):
    Father.__init__(self, eye_color) if eye_color is not None else Father.__init__(self)
    Mother.__init__(self, hair_color) if hair_color is not None else Mother.__init__(self)
    
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("John", 24, "green", "black")
print(c1.eye_color)
print(c1.hair_color)
print(c1.represent(5))

# GrandFather-ის represent() მეთოდის გამოძახება c1 ობიექტიდან
GrandFather.represent(c1)
super(Father, c1).represent()

print()
  
print(Child.mro(), "\n")
print(Child.__mro__)
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py temp.py 
green
black
25
represent
represent

[<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class '__main__.Mother'>, <class 'object'>] 

(<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class '__main__.Mother'>, <class 'object'>)

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

__შეიძლება გამოვტოვოთ__

---
---
---

ახლა `GrandFather` კლასს გადავცეთ ატრიბუტი `pension`

`main.py`
```python
class GrandFather:
  def __init__(self, pension):
    self.pension = pension


  def represent(self):
    print(f"My pension is {self.pension} GEL")


class Father(GrandFather):
  def __init__(self, pension, eye_color='brown'):
    super().__init__(pension)

    self.eye_color = eye_color


  def represent(self, x):
    return x ** 2


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color='blonde'):
    self.hair_color = hair_color


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, name, age, pension, eye_color=None, hair_color=None):
    Father.__init__(self, pension, eye_color) if eye_color is not None else Father.__init__(self, pension)
    Mother.__init__(self, hair_color) if hair_color is not None else Mother.__init__(self)
    
    self.name = name
    self.age = age


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("John", 24, 1500, "green", "black")
print(c1.eye_color)
print(c1.hair_color)
print(c1.represent(5))

# GrandFather-ის represent() მეთოდის გამოძახება c1 ობიექტიდან
GrandFather.represent(c1)
super(Father, c1).represent()

print()

print(Child.mro(), "\n")
print(Child.__mro__, "\n")

print(c1.pension)
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py temp.py 
green
black
25
My pension is 1500 GEL
My pension is 1500 GEL

[<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class '__main__.Mother'>, <class 'object'>] 

(<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class '__main__.Mother'>, <class 'object'>)

1500

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---
---
---


---

რა არის პოლიმორფიზმი?
	* *სხვადასხვა კლასში მეთოდების გადაწერა (იგუსლისხმება მშობელი და შვილობილი კლასები)*

`main.py`
```python
# გავიხსენოთ პოლიმორფიზმი

class GrandFather:
  def represent(self):
    print("GrandFather")


class Father(GrandFather):
  def __init__(self, eye_color='brown'):
    self.eye_color = eye_color


  def represent(self):
    print("Father")


  def sing(self):
    print("Can sing")


class Mother:
  def __init__(self, hair_color='blonde'):
    self.hair_color = hair_color


  def represent(self):
    print("Mother")


  def dance(self):
    print("Can dance")


class Child(Father, Mother):
  def __init__(self, name, age, eye_color=None, hair_color=None):
    Father.__init__(self, eye_color) if eye_color is not None else Father.__init__(self)
    Mother.__init__(self, hair_color) if hair_color is not None else Mother.__init__(self)
    
    self.name = name
    self.age = age


  def represent(self):
    print("Child")


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("John", 24, "green", "black")

c1.represent()
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Child

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 

```

---

`represent` მეთოდი დავაკომენტაროთ შვილობილ კლასში და ვნახოთ რა დაიბეჭდება 

`main.py`
```python
...

class Child(Father, Mother):
  def __init__(self, name, age, eye_color=None, hair_color=None):
    Father.__init__(self, eye_color) if eye_color is not None else Father.__init__(self)
    Mother.__init__(self, hair_color) if hair_color is not None else Mother.__init__(self)
    
    self.name = name
    self.age = age


  # def represent(self):
  #   print("Child"


  def talk(self):
    print(f"Hi, my name is {self.name} and I am {self.age} years old")


# ===============
c1 = Child("John", 24, "green", "black")

c1.represent()

```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Father

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

ახლა `Father` კლასშიც იგიევ გავაკეთოთ

`main.py`
```python
...

class Father(GrandFather):
  def __init__(self, eye_color='brown'):
    self.eye_color = eye_color
  
  
  # def represent(self):
  #   print("Father")
  
  
  def sing(self):
    print("Can sing")
 
...

# ===============
c1 = Child("John", 24, "green", "black")

c1.represent()
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
GrandFather

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 

```

---

`GrandFather` კლასშიც დავაკომენტაროთ იგივე მეთოდი

`main.py`
```python
class GrandFather:
  # def represent(self):
  #   print("GrandFather")
  
  ...
  
,,,

# ===============
c1 = Child("John", 24, "green", "black")

c1.represent()
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Mother

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 

```

---

საქმე გვაქვს კლასების მეთოდების გამოძახების თამნიმდევრობასთან – `MRO(Method Resolution Order)`

`class Child(Father, Mother):` აღწერაში შვილობილ კლასს გადაეცემა ორი მშობელი კლასი ასეთი თანმიმდევრობით:

1. `Father`
2. `Fateher`ის მშობელი კლას(ებ)ი, ამ შემთხვევაში `GrandFather`
3. `Mother`
4. `object`

შესაძლებელია ეს თანმიმდევრობა დავბეჭდოთ

`main.py`
```python
...

# ===============
c1 = Child("John", 24, "green", "black")

c1.represent()

print()

print(Child.mro(), "\n")
print(Child.__mro__, "\n")
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Mother

[<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class '__main__.Mother'>, <class 'object'>] 

(<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.GrandFather'>, <class '__main__.Mother'>, <class 'object'>) 


AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

პრეზენტაციიდან წამოვიღოთ კლასები და ვისაუბროთ რა განსხვავებაა აქ

`main.py`
```python
# პრეზენტაციიდან წამოვიღოთ კლასები და ვისაუბროთ რა განსხვავებაა აქ

class A:
  def Method(self):
    print('A')


class B(A):
  def method(self):
    print('B')


class C(A):
  def method(self):
    print('C')


class D(B, C):
  def method(self):
    ...


# =================
print(D.__mro__)



#       A
#     /  \
#    B    C
#     \  /
#      D
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
(<class '__main__.D'>, <class '__main__.B'>, <class '__main__.C'>, <class '__main__.A'>, <class 'object'>)

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

### აბსტრაქტული კლასები – Abstract Base Classes

ეს არის კლასი, რომელსაც არ გააჩნია ეგზემპლარი, მაგრამ ჰყავს მემკვიდრე კლასები.

შეიძლება ითქვას ვქმნით კლასს, რომელიც წარმოადგენს შაბლონს.

`main.py`
```python
# აბსტრაქტული კლასები – Abstract Base Classes

from abc import ABC, abstractmethod

class Shape(ABC):
  @abstractmethod
  def area(self):
    ...


  @abstractmethod
  def perimeter(self):
    ...


class Circle(Shape):
  def __init__(self, radius):
    self.radius = radius


  def area(self):
    return 3.14 * self.radius ** 2


  def perimeter(self):
    return 2 * 3.14 * self.radius


class Rectangle(Shape):
  def __init__(self, width, height):
    self.width = width
    self.height = height


  def area(self):
    return self.width * self.height


  def perimeter(self):
    return 2 * (self.width + self.height)


class Traingle(Shape):
  def __init__(self, a, b, c):
    self.a = a
    self.b = b
    self.c = c


  def area(self):
    p = self.perimeter() / 2

    return (p * (p - self.a) * (p - self.b) * (p - self.c)) ** 0.5


  def perimeter(self):
    return self.a + self.b + self.c


# ==================
circle1 = Circle(5)
print("Circle area:", circle1.area())
print("Circumference:", circle1.perimeter(), "\n")

rect1 = Rectangle(20, 10)
print("Rectangle area:", rect1.area())
print("Rectangle perimeter:", rect1.perimeter(), "\n")

triangle1 = Traingle(3, 4, 5)
print("Triangle area:", triangle1.area())
print("Treinagle perimeter:", triangle1.perimeter(), "\n")
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Circle area: 78.5
Circumference: 31.400000000000002 

Rectangle area: 200
Rectangle perimeter: 60 

Triangle area: 6.0
Treinagle perimeter: 12 


AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

### მაგიური მეთოდები – Magic Methods (Dunder Methods)

##### მეთოდები `__str__()`, `__repr__()`, `__format__()`

`main.py`
```python
# მაგიური მეთოდები – Magic Methods

# მეთოდები __str__(), __repr__(), __format__()

class Vector:
  def __init__(self, x, y):
    self.x = x
    self.y = y


  def __str__(self):
    return f"{self.x}, {self.y}"


  def __repr__(self):
    return f"Vector({self.x}, {self.y})"


  def __format__(self, format_spec):
    if format_spec == "x":
      return str(self.x)
    elif format_spec == "y":
      return f"{self.y}"

    return f"Point({self.x}, {self.y})"


# ==================
vector1 = Vector(1, 2)

print(vector1)
print(repr(vector1), "\n")

print(f"{vector1}")
print(f"{vector1.x}")
print(f"{vector1.y}\n")

print(format(vector1))
print(format(vector1, "x"))
print(format(vector1, "y"), "\n")


# __format__() განსაკუთრებით გამოსადეგია მაშინ, როდესაც ერთი ობიექტის სხვადასხვა ფორმატით წარმოდგენა გვჭირდება.
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
1, 2
Vector(1, 2) 

Point(1, 2)
1
2

Point(1, 2)
1
2 


User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

##### მეთოდი `__call__`

Python-ში **`__call__()` მაგიური მეთოდი** საშუალებას გვაძლევს, კლასის ობიექტი გამოვიძახოთ ისე, თითქოს ის ფუნქცია იყოს.

`__call__()` მეთოდი ჩვეულებრივ ობიექტს აქცევს გამოძახებად ობიექტად (_Callable Object_).

ეს შესაძლებლობა განსაკუთრებით სასარგებლოა დეკორატორების, ფუნქციის მსგავსი ობიექტებისა და მდგომარეობის შემნახველი კლასების შექმნისას.

`main.py`
```python
# მეთოდი __call__()

class Person:
  def __init__(self, name):
    self.name = name

  def __call__(self):
    return f"Hello, {self.name}!"


# ================
p1 = Person("John")

print(p1())
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Hello, John!

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

**`__call__()` მეთოდი პარამეტრებით

`main.py`
```python
# __call__() მეთოდი პარამეტრებით

class Calculator:
  def __call__(self, a, b):
    return a + b


# ====================
calc = Calculator()

print(calc(10, 20))
print(calc(50, 30))
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
30
80

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

**`__call__()` და `__init__()` მეთოდების განსხვავება

`main.py`
```python
class Counter:
  def __init__(self):
    self.count = 0

    print("__init__ called")


  def __call__(self):
    self.count += 1

    return self.count


# ======================
counter = Counter()

print(counter())
print(counter())
print(counter())

print(counter.__call__())
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
__init__ called
1
2
3
4

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

__რა მოხდა?__

`__init__()`

- გამოიძახება ობიექტის ინიციალიზაციისას.
- ქმნის `count` ატრიბუტს.
- ანიჭებს საწყის მნიშვნელობას `0`.


`__call__()`

- გამოიძახება ყოველ ჯერზე, როდესაც ობიექტს `()` ფრჩხილებით ვიძახებთ.
- ზრდის `count` ატრიბუტის მნიშვნელობას.
- აბრუნებს განახლებულ მნიშვნელობას.

მნიშვნელოვანია, რომ `__call__()` არ ქმნის ახალ ობიექტს. ის მუშაობს უკვე არსებულ ობიექტზე.

---

__`callable()` ფუნქცია__

`main.py`
```python
# __callable() ფუნქცია__

class A:
  pass


class B:
  def __call__(self):
    print("Called!")


# ================
a = A()
b = B()

print(callable(a))
print(callable(b))
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
False
True

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

__დასკვნა__

| მეთოდი       | დანიშნულება                             |
| ------------ | --------------------------------------- |
| `__init__()` | ობიექტის ინიციალიზაცია                  |
| `__str__()`  | ობიექტის ტექსტური წარმოდგენა            |
| `__repr__()` | ობიექტის ოფიციალური ტექსტური წარმოდგენა |
| `__call__()` | ობიექტის ფუნქციის მსგავსად გამოძახება   |

**მთავარი:** `__call__()` მეთოდი ჩვეულებრივ ობიექტს აქცევს გამოძახებად ობიექტად (_Callable Object_).

ეს შესაძლებლობა განსაკუთრებით სასარგებლოა დეკორატორების, ფუნქციის მსგავსი ობიექტებისა და მდგომარეობის შემნახველი კლასების შექმნისას.

---

### დესკრიპტორები – Descriptors

`main.py`
```python
# დესკრიპტორები – Descriptors

class PositiveNumber:
  """Enforces positive numeric values"""
  
  
  def __init__(self, name):
    self.name = f"_{name}"


  def __get__(self, instance, owner):
    if instance is None:
      return self

    return getattr(instance, self.name)
  
  
  def __set__(self, instance, value):
    if value < 0:
      raise ValueError(f"{self.name} must be positive")

    setattr(instance, self.name, value)


  def __delete__(self, instance):
    raise AttributeError("Cannot delete attribute")


class BankAccount:
  balance = PositiveNumber("balance")
  credit_limit = PositiveNumber("credit_limit")
  
  
  def __init__(self, balance=0, credit_limit=1000):
    self.balance = balance
    self.credit_limit = credit_limit


# ===============
acc = BankAccount(500)

print(acc.balance) # 500

acc.balance = -100 # Raises ValueError

# acc.balance = 100
# print(acc.balance)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
500
Traceback (most recent call last):
  File "E:\__lessons__\__2027__\PP-2027\ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები\main.py", line 842, in <module>
    acc.balance = -100 # Raises ValueError
    ^^^^^^^^^^^
  File "E:\__lessons__\__2027__\PP-2027\ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები\main.py", line 818, in __set__
    raise ValueError(f"{self.name} must be positive")
ValueError: _balance must be positive

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

### კონტექსტ მენეჯერი – Context Manager

კონტექსტ მენეჯერი გამოიყენება ფაილების ავტომატურად დახურვისთვის.

შესაძლებელია ჩვენი კონტექსტ მენეჯერები დავწეროთ. სიმართლე გითხრათ ხშირად არ გამოვიყენებთ, უბრალოდ `with` ოპერატორს რომ ვწერთ, ფაილი რომ იხსნება და შემდეგ ავტომატურად იხურება, აქ რა ხდება რაღაც დონეზე უნდა გვესმოდეს.

პატარა მაგალითი განვიხილოთ.


`main.py`
```python
# კონტექსტ მენეჯერი – Context Manager

class FileManager:
  def __init__(self, file_name, mode):
    self.file_name = file_name
    self.mode = mode


  def __enter__(self):
    print("Entering...")

    self.file = open(self.file_name, self.mode)

    return self.file


  def __exit__(self, exc_type, exc, tb):
    print("Exiting...")

    self.file.close()


# ==================
with FileManager("test.txt", mode='w') as f:
  f.write("Hello, world!")

print("Done...")
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Entering...
Exiting...
Done...

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---

### მომხმარებლის მიერ განსაზღვრული გამონაკლისები – Custom Exceptions

`main.py`
```python
# მომხმარებლის მიერ განსაზღვრული გამონაკლისები – Custom Exceptions

from datetime import datetime


class BankingError(Exception):
  """Base class for all banking-related errors."""


  def __init__(self, message, account_id=None):
    super().__init__(message)

    self.account_id = account_id
    self.timestamp = datetime.now()


def main(balance):
  if balance < 0:
    raise BankingError(f"Balance cannot be negative")


# ===============
# main(-100)

try:
  main(-100)
except BankingError as e:
  # print(e)
  print(e, BankingError(e).timestamp)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ py main.py 
Balance cannot be negative 2026-12-31 21:56:16.365287

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 18 – მრავალმხრივი მემკვიდრეობითობა, MRO, აბსტრაქტული კლასები (main)
$ 
```

---
