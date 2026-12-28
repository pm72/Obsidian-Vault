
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
	* *სხვადასხვა კლასში მეთოდების გადაწერა*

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

საქმე გვაქვს კლასების გამოძახების თამნიმდევრობასთან – `MRO(Method Resolution Order)`

`class Child(Father, Mother):` აღწერაში შვილობილ კლასს გადაეცემა ორი მშობელი კლასი ასეთი თანმიმდევრობით:

1. `Father`
2. `Fateher` მშობელი კლას(ებ)ი, ამ შემთხვევაში `GrandFather`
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


class Trainglw(Shape):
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

triangle1 = Trainglw(3, 4, 5)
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











`main.py`
```python

```

`bash`
```bash

```

---

