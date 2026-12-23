
პროგრამას შევაქმნევინოთ `csv` ფაილი `files`  დირექტორიაში (გამოვიყენოთ `os` მოდული და `mkdir/makedirs` ფუნქცია).

* ***`writer` ობიექტი – მონაცემების ჩაწერა `CSV` ფაილში

	*შევქმნათ სიის/კორტეჟის სტრუქტურა და ჩავწეროთ ფაილში.

```python
head = ('Name', 'Subject', 'Score')
data = (
  ('John', 'Python', 89),
  ('Jane', 'Python', 85),
  ('Tim', 'Java', 98),
  ('Tom', 'HTML/CSS', 78),
)
```

`main.py`
```python
# პროგრამას შევაქმნევინოთ csv ფაილი files  დირექტორიაში (გამოვიყენოთ os მოდული და mkdir/makedirs ფუნქცია).

# writer ობიექტი – მონაცემების ჩაწერა CSV ფაილში

# შევქმნათ სიის/კორტეჟის სტრუქტურა და ჩავწეროთ ფაილში.
# head = ('Name', 'Subject', 'Score')
# data = (
#   ('John', 'Python', 89),
#   ('Jane', 'Python', 85),
#   ('Tim', 'Java', 98),
#   ('Tom', 'HTML/CSS', 78),
# )

import os, csv

folder = "files\\csv"
filename = "data1.csv"

# დირექტორიის შექმნა
os.makedirs(folder, exist_ok=True)
filename = os.path.join(folder, filename)

head = ('Name', 'Subject', 'Score')
data = (
  ('John', 'Python', 89),
  ('Jane', 'Python', 85),
  ('Tim', 'Java', 98),
  ('Tom', 'HTML/CSS', 78),
)

with open(filename, mode='w', encoding='utf-8', newline='') as file:
  writer = csv.writer(file)

  writer.writerow(head)
  writer.writerows(data)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ py main.py 

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ 
```

`files/csv/data1.csv`
```csv
Name,Subject,Score
John,Python,89
Jane,Python,85
Tim,Java,98
Tom,HTML/CSS,78

```

---

* ***`reader` ობიექტი – მონაცემების წაკითხვა `CSV` ფაილიდან

`main.py`
```python
# reader ობიექტი – მონაცემების წაკითხვა CSV ფაილიდან

import os, csv

folder = "files\\csv"
filename = "data1.csv"

# დირექტორიის შექმნა
os.makedirs(folder, exist_ok=True)
filename = os.path.join(folder, filename)

with open(filename, mode='r', encoding='utf-8') as file:
  reader = csv.reader(file)

  print(reader, "\n")

  for row in reader:
    # print(row)

    print(f"  {row[0]:<15}{row[1]:<20}{row[2]}")
    print("-" * 44)
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ py main.py 
<_csv.reader object at 0x000001EFFEDD88E0> 

  Name           Subject             Score
--------------------------------------------
  John           Python              89
--------------------------------------------
  Jane           Python              85
--------------------------------------------
  Tim            Java                98
--------------------------------------------
  Tom            HTML/CSS            78
--------------------------------------------

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ 
```

---

* ***`Dictwriter` ობიექტი – ლექსიკონის ჩაწერა ფაილში

```python
data = [
  {'name': 'Dato', 'age': 25, 'phone': "555 80 70 50"},
  {'name': 'Nika', 'age': 23, 'phone': "595 15 18 21"},
  {'name': 'Koba', 'age': 27, 'phone': "557 98 97 96"},
  {'name': 'Lika', 'age': 22, 'phone': "599 90 95 00"},
]
```

`main.py`
```python
# Dictwriter ობიექტი – ლექსიკონის ჩაწერა ფაილში

# data = (
#   {'name': 'Dato', 'age': 25, 'phone': "555 80 70 50"},
#   {'name': 'Nika', 'age': 23, 'phone': "595 15 18 21"},
#   {'name': 'Koba', 'age': 27, 'phone': "557 98 97 96"},
#   {'name': 'Lika', 'age': 22, 'phone': "599 90 95 00"},
# )


import os, csv

folder = "files\\csv"
filename = "data2.csv"

# დირექტორიის შექმნა
os.makedirs(folder, exist_ok=True)
filename = os.path.join(folder, filename)

data = (
  {'name': 'Dato', 'age': 25, 'phone': "555 80 70 50"},
  {'name': 'Nika', 'age': 23, 'phone': "595 15 18 21"},
  {'name': 'Koba', 'age': 27, 'phone': "557 98 97 96"},
  {'name': 'Lika', 'age': 22, 'phone': "599 90 95 00"},
)

with open(filename, mode='w', encoding='utf-8', newline='') as file:
  writer = csv.DictWriter(file, fieldnames=data[0].keys())

  writer.writeheader()
  writer.writerows(data)
  writer.writerow(
    {
      'name': 'Elene',
      'age': 22,
      'phone': '558 20 57 41'
    }
  )
```

`bash`
```bash
User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ py main.py 

User@DESKTOP-BLC9QHT MINGW64 /e/__lessons__/__2027__/PP-2027/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ 
```

`files/csv/data2.csv`
```csv
name,age,phone
Dato,25,555 80 70 50
Nika,23,595 15 18 21
Koba,27,557 98 97 96
Lika,22,599 90 95 00
Elene,22,558 20 57 41

```

---

* ***`DictReader()`ობიექტი – მონაცემების წაკითხვა ფაილიდან

`main.py`
```python
# DictReader()ობიექტი – მონაცემების წაკითხვა ფაილიდან

import os, csv

folder = "files\\csv"
filename = "data2.csv"

# დირექტორიის შექმნა
os.makedirs(folder, exist_ok=True)
filename = os.path.join(folder, filename)

try:
  with open(filename, mode='r', encoding='utf-8') as file:
    # reader = csv.DictReader(file)
    reader = tuple(csv.DictReader(file))

    # print(reader, "\n")

    head = tuple(reader[0].keys())

    print(f"\n  {head[0]:<15}{head[1]:<10}{head[2]}")
    print("-" * 41)

    for row in reader:
      # print(row)

      print(f"  {row['name']:<15}{row['age']:<10}{row['phone']}")
      print("-" * 41)
except FileNotFoundError:
  print(f"File '{filename}' not found")
```

`bash`
```bash
AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ py main.py 

  name           age       phone
-----------------------------------------
  Dato           25        555 80 70 50
-----------------------------------------
  Nika           23        595 15 18 21
-----------------------------------------
  Koba           27        557 98 97 96
-----------------------------------------
  Lika           22        599 90 95 00
-----------------------------------------
  Elene          22        558 20 57 41
-----------------------------------------

AD1tbilisi199@A3337-81 UCRT64 ~/Desktop/__lesson__/__PP-2027__/ლექცია 15 – ფაილებთან მუშაობა და კონტექსტ-მენეჯერები (main)
$ 
```

---
