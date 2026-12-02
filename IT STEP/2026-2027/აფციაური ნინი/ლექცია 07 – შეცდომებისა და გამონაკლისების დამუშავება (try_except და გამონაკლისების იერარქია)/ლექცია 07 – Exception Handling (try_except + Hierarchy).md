### სხვადასხვა სახის შეცდომები

განვიხილოთ ასეთი შემთხვევა: მომხამრებელს მოვთხოვოთ რიცხვის შეტანა და შემდეგ არითმეტიკულ მოქმედებაში მისი გამოყენება ვცადოთ.

`main.py`

```python
num = input("Enter a number: ")

print(num + 10)
```

![[Pasted image 20261129140031.png]]

---

მივიღეთ `typeError` შეცდომა. საჭიროა შეტანილი რიცხვი, რომელიც სტრიქონია გარდავქმნათ რიცხვით მონაცემში. ამისთვის გვაქვს სამი ფუნქცია: `int(), float(), eval()`.

`main.py`

```python
num = input("Enter a number: ")
num = int(num)

print(num + 10, "\n")


num = int(input("Enter a number: "))

print(num + 10)
```

![[Pasted image 20261129140523.png]]

---

ახლა მთელი რიცხვის მაგივრად ავკრიფოთ ათწილადი

`main.py`

```python
num = int(input("Enter a number: "))

print(num + 10)
```

![[Pasted image 20261129140704.png]]

---

ვხედავთ `ValueError` შეცდომას.

პროგრამირებაში გვაქვს სამი სახის შეცდომა: სინტაქსური, გაშვების დროის შეცდომა – `Runtime Error` და ლოგიკური .

სინტაქსურ შეცდომაზე პროგრამა არ გაეშვება

`Runtime Error` – პროგრამის გაშვებისას ვხედავთ.

ლოგიკური შეცდომისას პროგრამა არ ჩერდება და ვიღებთ არასწორ შედეგს. ყველანაირი ვალდებულება ეკისრება პროგრამისტს.

* ***ჩავწეროთ სინტაქსური შეცდომების მაგალითები: 

```python
x = 2

if x > 5
  print(x)
```

```python
name = 'Linda'

if name == 'Linda'
  print(f"Hello {name}!")
```

შედეგი:

```python
SyntaxError: expected ':'
```

---

* ***Runtime Error / Exception (გაშვების დროის შეცდომა)

1.
```python
namne = Linda
```

შედეგი:

```python
NameError: name 'Linda' is not defined
```

2.
```python
num = int(input("Number: "))
result = 10 / num
```

თუ მომხმარებელი შეიყვანს `0`-ს:

```python
ZeroDivisionError: division by zero
```


3,
```python
number = int("abc")
```

შედეგი:

```python
ValueError: invalid literal for int() with base 10: 'abc'
```

---

* ***Logical Error (ლოგიკური შეცდომა)

```python
length = 5
width = 4

area = length + width
print(area)
```

პროგრამა იმუშავებს, მაგრამ ფართობის ნაცვლად გამოითვლის `9`-ს, რადგან `*` უნდა ყოფილიყო გამოყენებული.

![[Pasted image 20261129150157.png]]


სინტქსური და `Runtime Error` შეცდომების აღმოფხვრა გაცილებით მარტივია ვიდრე ლოგიკურისა.

ლოგიკური შეცდომები წარმოიშვება აპლიკაციის გაშვებისას.

მომხმარებელს ვთხოვოთ ორი რიცხვის შეტანა და დავბეჭდოთ განაყოფი. შეცდომა აღიძვრება თუ მნიშვნელი ნული იქნება.

`main.py`

```python
number1 = int(input("Enter a number1: "))
number2 = int(input("Enter a number2: "))

result = number1 / number2

print(result)
```

![[Pasted image 20261201093457.png]]

---

ვხედავთ ორი სახის შეცდომას:
* ***ZeroDivisionError: division by zero;
* ***ValueError: invalid literal for int() with base 10: 'vrg'

შეცდომებისგან თავის ასარიდებლად უნდა ვიხელმძღვანელოთ `try .. except` ბლოკით.

### try .. except

`main.py`

```python
# try .. except

try:
  number1 = int(input("Enter a number1: "))
  number2 = int(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except:
  print("Something went wrong")
```

![[Pasted image 20261201094726.png]]

---

შეიძლება თუ არა `if .. else`-ით გავაკეთოთ იგივე?

შეიძლება, მაგრამ ყველა ხაზზე მოგვიწევს შემოწმებების ჩაწერა და ძალიან გრძელი კოდი გამოვა, კოდის აღქმა საგრძნობლად გაძნელდება.

არის მომენტები სადაც შეიძლება `if .. else`-ის გამოყენება, მაგრამ არა ამ შემთხვევაში.

გამზადებული `try .. except` ბლოკი მეტად კომფორტულია.

ჩვენი კოდი მაინც არ არის სრულყოფილი. კი გვაქვს გათვალისწინებული შეცდომები, მაგრამ გამონაკლისები ბევრია და ჯობია ყველა სათითაოდ აღვწეროთ. მაგ.: ნულზე გაყოფის შეცდომა ცალკე ბლოკში იყოს, `ValueError` – ცალკე და ა.შ. ასეთი მიდგომა გაამარტივების პროგრამის აღქმას.

ჩვენს შემთხვევაში ყველა სახის შეცდომის დაჭერისას მხოლოდ ერთი პასუხი გვაქვს: `Something went wrong` .

არის კიდევ ასეთი ტიპის შეცდომა: `KeyboardInterrupt` – როცა იძულებით ვაჩერბთ ტერმინალიდან.

`main.py`

```python
for i in range(10 ** 10):
  print(i)
```

![[Pasted image 20261201100147.png]]

---

დავიჭიროთ `try .. except`-ით.

`main.py`

```python
try:
  for i in range(10 ** 10):
    print(i)
except:
  print("Something went wrong")
```

![[Pasted image 20261201100742.png]]

---

აქაც პასუხია `Something went wrong` .

ჩავამატოთ კიდევ ერთი ციკლი...

`main.py`

```python
try:
  for i in range(10 ** 10):
    print(i)
except:
  print("Something went wrong")

for i in range(10 ** 15):
  print("After exception")
```

![[Pasted image 20261201100742.png]]
![[Pasted image 20261201101316.png]]

---

პროგრამა `try .. except`-ით არ გაჩერდა. წესით უნდა გაჩერებულიყო.

`except` იჭერს შეცდომას, მაგრამ არ აჩერებს პროგრამას.

დავუბრუნდეთ წინა მაგალითს. გვაქვს ორი სახის შეცდომა და ორივეს ჩავუწერიოთ თავთავიანთი `except` ბლოკი:

`main.py`

```python
try:
  number1 = int(input("Enter a number1: "))
  number2 = int(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
```

![[Pasted image 20261201102517.png]]

---

ყველა შეცდომის აღწერაა საჭირო.


`main.py`

```python
try:
  number1 = int(input("Enter a number1: "))
  number2 = int(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
except ValueError:
  print("Please enter a number")
```

![[Pasted image 20261201103415.png]]

---

აქ გვაქვს პრობლება რიცხვების გარდაქმნასთან. ათწილადი რიცხვის შეტანისას პროგრამა გვიბეჭდავს „შეიტანე რიცხვიო“. ეს გამოწვეული სტრიქონული ათწილადი რიცხვის მთელ ტიპად გარდაქმნის მცდელობისას.

`number1 = int(input("Enter a number1: "))`

უნდა ჩავწეროთ

`number1 = float(input("Enter a number1: "))`

ან

`number1 = eval(input("Enter a number1: "))`

`eval()` ფუნქცია ჯობია, რადგან მთელი რიცხვი მთელ ტიპად გარდაქიმნება, ათწილადი – ათწილადად. მთავარია რიცხვი სწორად შეიტანოს მომხმარებელმა.

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
except ValueError:
  print("Please enter a number")
```

![[Pasted image 20261201104943.png]]

---

ბოლო შეცდომას იწვევს `eval()` ფუნქცია. იგი რეაგირებს ასევე სტრიქონის შეტანისას: `NameError`.

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
except (ValueError, SyntaxError, NameError):
  print("Please enter a valid number")
```

![[Pasted image 20261201105358.png]]

---

მაგრამ სტუდენტებისთვის `eval()`-ის სწავლება ჩვეულებრივ არ არის რეკომენდებული.

თუ გვინდა, რომ:

* ***5 დარჩეს int
* ***5.7 იყოს float
* ***abc, 2.36.9 და მსგავსი მნიშვნელობები შეცდომაში გადავიდეს

მაშინ კოდი შევცვალოთ ასე:

`main.py`

```python
try:
  number1 = input("Enter a number1: ")
  number2 = input("Enter a number2: ")

  number1 = int(number1) if '.' not in number1 else float(number1)
  number2 = int(number2) if '.' not in number2 else float(number2)

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
except ValueError:
  print("Please enter a valid number")
```

![[Pasted image 20261201110239.png]]

---

დავტოვოთ `eval()`.

ახლა ჩვენს კოდში ჩავწეროთ ე.წ. „გამოგონილი შეცდომა“. ვცადოთ არარსებული ფაილის გახსნა. აქ ვნახოთ `Exception`-ის მაგალითი.

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  open('data.txt')

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
except (ValueError, SyntaxError, NameError):
  print("Please enter a valid number")
```

![[Pasted image 20261201112822.png]]

---

საერთოდ ბევრი `except:` ბლოკის დაწერა არ ითვლება პროგრამირების კარგ სტილად. ჩამოვწერთ მოცემულ მომენტში კრიტიკულ რამოდენიმე შეცდომას და სხვა შეცდომის აღძვრისას ვიყენებთ ___Exception___ საკვანძო სიტყვას (`keyword`). 

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  open('data.txt')

  result = number1 / number2

  print(result)
except ZeroDivisionError:
  print("You can't divide by zero")
except (ValueError, SyntaxError, NameError):
  print("Please enter a valid number")
except Exception as e:
  print(e)
```

![[Pasted image 20261201114223.png]]

---

`except Exception as e:` აუცილებლად ბოლოში უნდა ეწეროს.
წინააღმდეგ შემთხვევაში მხოლოდ `except Exception as e:` გაეშვება, ხოლო დანარჩენ ბლოკებს აღარ შეეხება. თუმცა პროგრამა გააგრძელებს მუშაობას.

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  # open('data.txt')

  result = number1 / number2

  print(result)
except Exception as e:
  print(e)
except ZeroDivisionError:
  print("You can't divide by zero")
except (ValueError, SyntaxError, NameError):
  print("Please enter a valid number")


print("OK!")
print("OK!")
print("OK!")
```

![[Pasted image 20261201115854.png]]

---

### raise

კოდში შეცდომის აღმოჩენისას `python` გვიბრუნებს შეტყობინებას. თუმცა შესაძლებელია კონკრეტულ შემთხვევაში ჩვენც გამოვიწვიოთ შეცდომა. ეს ხდევა `raise`-ის საშუალებით.

__მაგალითი__. გვაქვს რაიმე რიცხვების სია და თუ შეგვხვდა ნული გამოვიწვიოთ ხელოვნური შეცდომა.

`main.py`

```python
arr = [1, 2, 3, 4, 5, 6, 7, 0]

for i in arr:
  if i == 0:
    raise ValueError("Zero is not allowed")
```

![[Pasted image 20261201121403.png]]

---

სახარბიელო შედეგი არ გვაქვს. ჯობია `try .. escept` ბლოკში მოვათავსოთ კოდი:

`main.py`

```python
try:
  arr = [1, 2, 3, 4, 5, 6, 7, 0]

  for i in arr:
    if i == 0:
      raise ValueError("Zero is not allowed")
except ValueError as e:
  print(e)
```

![[Pasted image 20261201121944.png]]

---

### else და finally

#### else

`try .. except .. else` კონსტრუქციაში `else` ბლოკი ამოქმედდება მხოლოდ იმ შემთხვევაში თუ `except` ბლოკი არ გაეშვება. სხვა სიტყვებით რომ ვთქვათ, გამონაკლისი არ არის აღძრული, ყველაფერი უშეცდომოდ მუშაობს.

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except Exception as e:
  print(e)
else:
  print("Everything is fine")
```

![[Pasted image 20261201125101.png]]

---

შეიძლება, უფრო სწორად `print(result)` გადავიტანოთ `else` ბლოკში, რაც ლოგიკურად სწორია. გამოთვლა დამთავრდება  და შედეგი იბეჭდება. ეს არის ყველაზე ბოლო მოქმედება. ამიტომ გამოსატან ინფორმაციას ვათავსებთ `else` ბლოკში. 

`main.py`

```python
try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  result = number1 / number2  
except Exception as e:
  print(e)
else:
  print(result)
  print("Everything is fine")
```

![[Pasted image 20261201223124.png]]

---

#### finaly


```python
# finally

try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  result = number1 / number2
except Exception as e:
  print(e)
else:
  print("Everything is fine")
finally:
  print(result)
  print("The code is done")
```

![[Pasted image 20261201223959.png]]

---

`main.py`

```python
# finally

try:
  number1 = eval(input("Enter a number1: "))
  number2 = eval(input("Enter a number2: "))

  result = number1 / number2

  print(result)
except Exception as e:
  print(e)
else:
  print("Everything is fine")
finally:
  print("The code is done")
```

![[Pasted image 20261201125549.png]]

---

რა დროს გამოგვადგება `finally` ბლოკი?

მარტივად რომ ვთქვათ ხსენებული ბლოკი გვჭირდება დაკავშირებული სერვისის უსაფრთხო დახურვისთვის.

მაგ.: მონაცემთა ბაზასთან გავხსენით კავშირი (`connection`), ასევე ფაილებთან მუშაობისას, და ა.შ. 

გავხენით კავშირი, წარმატებით დავუკავშირდით კონკრეტუ;ლ სერვისს, მუშაობის პროცესში აღიძვრა შეცდომა, პროგრამა ავარიულად მთავრდება და კავშირი რომ უსაფრთხოდ დავასრულოთ `finally`  ბლოკში ჩავწერთ შესაბამის ინსტრუქციას.

წინააღმდეგ შემთხვევაში სერვისთან რჩება ღია კავშირი და შეიძლება მონაცემები დაზიანდეს.

`try .. except .. else .. finally` კონსტრუქციაში ჯერ ვწერთ `try`-ს, შემდეგ `except`, `else` და ბოლოს `finally`. თუმცა, ბოლო ორი შეიძლება არც დავწეროთ.

### Exception Hierarchy

ბრაუზერში ავკრიფოთ `python error hierarchy`, გადავით სურათების ჩანართში და ავირჩიოთ კარგი ხარისხიანი ილუსტრაცია.

![[Pasted image 20261201230150.png]]

---

([Python Built-in Exceptions (w3schools)](https://www.w3schools.com/python/python_ref_exceptions.asp))


### raise from

ძირითადად იყენებენ `framework`-ების შემქმნელები ბევრი შეცდომის დაჯგუფებისთვის. ჩაღრმავებას აზრი არ აქვს, უბრალოდ, თეორიის დონეზე განვიხილოთ.

`main.py`

```python
# raise from

try:
  raise ArithmeticError("Something went wrong") from ZeroDivisionError("Divided by zero")
except ArithmeticError as e:
  # print(e)
  print(e.__cause__)
```

![[Pasted image 20261201233331.png]]

---

### საკლასო დავალება

#### ასაკის გამოთვლა

* ***მიზანი: try-except სტრუქტურისა და ValueError შეცდომის დამუშავება.

დაწერეთ კოდი, რომელიც მომხმარებელს სთხოვს შეიტანოს დაბადების წელი (`input())` და ითვლის მის ასაკს (2026 − წელი).

![[Pasted image 20261202092420.png|20]]`try` ბლოკი
* ***გადაიყვანეთ შეყვანილი მონაცემი int()-ით. გამოითვალეთ ასაკი = 2026 − დაბადების_წელი. დაბეჭდეთ ასაკი.

![[Pasted image 20261202092457.png|20]]`except ValueError`
* ***თუ მომხმარებელი წლის ნაცვლად ტექსტს (მაგ: "ათასი") შეიყვანს, დაბეჭდეთ: "გთხოვთ შეიყვანოთ მხოლოდ ციფრები!  (Please enter only digits!)"

```python
try:
  birth_year = int(input("Please enter your birth year: "))

  age = 2026 - birth_year
except ValueError:
  print("Please enter only digits!")
else:
  print(f"You are {age} old.")
```

![[Pasted image 20261202093937.png]]

---

#### პაროლის ვალიდაცია

* ***მიზანი: raise-ის გამოყენება შეცდომის ხელოვნურად ამოსაგდებად და except-ით დაჭერა.

სთხოვეთ მომხმარებელს პაროლის შეყვანა `input()`-ის საშუალებით.

![[Pasted image 20261202092420.png|20]]სიგრძის შემოწმება
* ***თუ პაროლის სიგრძე (len()) 6 სიმბოლოზე ნაკლებია, ხელოვნურად ამოაგდეთ შეცდომა: raise ValueError("პაროლი ძალიან მოკლეა! – Password is too short!").

![[Pasted image 20261202092457.png|20]]`except ValueError as e`
* ***დაიჭირეთ ეს შეცდომა except ბლოკში და დაბეჭდეთ შეტყობინება: print(e).

```python
# Password Validator

try:
  password = input("Please enter password: ")

  if len(password) < 6:
    raise ValueError("Password is too short!")
except ValueError as e:
  print(e)
else:
  print("OK!")
```

![[Pasted image 20261202094852.png]]

---

