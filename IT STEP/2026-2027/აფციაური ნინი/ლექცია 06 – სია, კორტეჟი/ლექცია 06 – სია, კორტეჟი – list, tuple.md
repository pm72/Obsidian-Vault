### წინა მასალის გამეორება

სანამ უშუალოდ სიებზე გადავალთ განვიხილოთ ასეთი ჩანაწერი:

`main.py`

```python
# სანამ უშუალოდ სიებზე გადავალთ განვიხილოთ ასეთი ჩანაწერი:

# AI სტილი, გავლენა
is_vip = input("Are you a VIP? (yes/no): ").strip().lower() == "yes"
print(is_vip)
```

![[Pasted image 20261126120927.png]]

---

* ***გავიხსენოთ როგორ მუშაობს ჩადგმული ციკლი

`main.py`

```python
# გავიხსენოთ როგორ მუშაობს ჩადგმული ციკლი

for i in range(1, 5):
  for j in range(1, 5):
    print(f"i = {i}, {j = }")

  print()
```

![[Pasted image 20261126121529.png]]

---

* ***დავბეჭდოთ გამრავლების ცხრილი

`main.py`

```python
# დავბეჭდოთ გამრავლების ცხრილი

for i in range(1, 10):
  for j in range(1, 10):
    print(f"{i} * {j} = {i * j}", end='\t')

  print()
```

![[Pasted image 20261126123052.png]]

---

### სია – list

* ***ცარიელი სია

`lists.py`

```python
# ცარიელი სია

empty_lst = []
print(empty_lst)
print(type(empty_lst), "\n")

empty_lst = list()
print(empty_lst)
print(type(empty_lst), "\n")
```

![[Pasted image 20261126124316.png]]

---

* ***სიის შექმნა

`lists.py`

```python
# სიის შექმნა

numbers = [1, 2, 3, 4, 5]
print(numbers, "\n")

names = ["John", "Ann", "Bob", "Allice"]
print(names, "\n")

mixed_lst = [1, "Python", 3.14, True, 20, False]
print(mixed_lst, "\n")
```

![[Pasted image 20261126125146.png]]

---

სიაში შესაძლებელია სცადასხვა ტიპის მონაცემები მოვათავსოთ: მთელი, ათწილადი, სტრიქონი, სია და ა.შ.

სიის ელემენტებს ვწვდებით შესაბამისი ინდექსით, როგორც სტრიქონების შემთხვევაში.

`lists.py`

```python
my_list = [1, "str", [5, 8], 2.56, True]

print(my_list, type(my_list), id(my_list), "\n")

print(my_list[0], type(my_list[0]), id(my_list[0]))
print(my_list[1], type(my_list[1]), id(my_list[1]))
print(my_list[2], type(my_list[2]), id(my_list[2]))
print(my_list[-1], type(my_list[-1]), id(my_list[-1]), "\n")

# print(my_list[10])    # IndexError: list index out of range

print(my_list[2][0], type(my_list[2][0]), id(my_list[2][0]), "\n")
```

![[Pasted image 20261126125819.png]]

---

* ***ჭრები სიაში – List slicing

ჭრებიც ზუსტად ისევე გამოიყენება, როგორც სტრიქონებში

`lists.py`

```python
# ჭრები სიაში – List slicing

lst = [12, 8, 45, 109, 23, 61, 4, 11, 7, 69, 18]

print(lst[0:5])
print(lst[:5])
print(lst[5:])
print(lst[3:8])
print(lst[::2])
print(lst[::-1])
print(lst[::-3])
print(lst[-2:3:-1])
```

![[Pasted image 20261126195446.png]]

---

სიები წარმოადგენენ ცვლად მონაცემთა ტიპებს.

მოდით, სტრიქონებზე ვნახოთ...

`list.py`

```python
# სტრიქონები წარმოადგენენ უცლელ მონაცემთა ტიპებს

name = "Python"
print(name, id(name)) 

name = name.lower()
print(name, id(name)) 
```

![[Pasted image 20261126211539.png]]

---

რადიკალურად განსხვავებული სიტუაცია გვაქვს სიების შემთხვევაში

`list.py`

```python
# რადიკალურად განსხვავებული სიტუაცია გვაქვს სიების შემთხვევაში

numbers = [15, 21, 14, 87, 16, 2, 37]
print(numbers, id(numbers))

numbers.append(10)
print(numbers, id(numbers))
```

![[Pasted image 20261126212035.png]]

---

