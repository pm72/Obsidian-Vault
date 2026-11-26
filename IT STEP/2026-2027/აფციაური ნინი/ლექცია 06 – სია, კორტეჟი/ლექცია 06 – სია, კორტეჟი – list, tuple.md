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

`lists.py`

```python
my_list = [1, "str", [5, 8], 2.56, True]

print(my_list, type(my_list), id(my_list), "\n")

print(my_list[0], type(my_list[0]), id(my_list[0]))
print(my_list[1], type(my_list[1]), id(my_list[1]))
print(my_list[2], type(my_list[2]), id(my_list[2]))
print(my_list[-1], type(my_list[-1]), id(my_list[-1]), "\n")

print(my_list[2][0], type(my_list[2][0]), id(my_list[2][0]), "\n")
```

![[Pasted image 20261126125819.png]]

---

