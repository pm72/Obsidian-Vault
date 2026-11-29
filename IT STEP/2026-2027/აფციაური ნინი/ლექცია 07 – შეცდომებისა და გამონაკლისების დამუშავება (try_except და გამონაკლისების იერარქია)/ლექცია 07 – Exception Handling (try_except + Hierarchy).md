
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

პროგრამირებაში გვაქვს სამი სახის შეცდომა: სინტაქსური, `Runtime Error` და ლოგიკური 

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

ლოგიკური შეცდომები წარმოიშვება აპლიკაციის გაშვებისას

`main.py`

```python

```



---

