### ჩაშენებული მათემატიკური ფუნქციები

```python
print(abs(-5))
print(abs(1.5))

a = abs(-5.65)
print(a)
```
5
1.5
5.65


```python
print(min(1, 2, 3, 0, -10, 10))

b = min(1, 2, 3, 0, -10, 10)
print(b)

print()

print(max(1, 2, 3, 0, -10, 10))

b = max(1, 2, 3, 0, -10, 10)
print(b)
```
-10
-10

10
10


```python
print(pow(1, 2))

print(pow(6, 2))
print(6 ** 2)

print()

print(pow(49, 0.5))
print(pow(49, 1/2))
print(49 ** 0.5)
print(49 ** (1/2))

print()

print(pow(27, 1/3))
print(27 ** (1/3))
```
1
36
36

7.0
7.0
7.0
7.0

3.0
3.0


```python
print(round(7.8756, 2))
print(round(7.8, 2))
print(round(7.845575, 3))

print()

print(round(7.845575, -1))
print(round(784.5575, -2))
print(round(784.5575, -1))
```
7.88
7.8
7.846

10.0
800.0
780.0


```python
print(max(1, 2, abs(-3), -10))

print(max(1, 2, abs(min(10, 5, -3, 12, 7)), -10))
```
3 3


```python
import math

print(math.ceil(5.2))
print(math.ceil(-5.2))

print()

print(math.floor(5.99))
print(math.floor(-3.38))

print()

print(math.factorial(6))  # 1 * 2 * 3 * 4 * 5 * 6

print()

print(math.trunc(2.56))  # print(int(2.56))
print(type(math.trunc(2.56)))

print()

print(math.sqrt(49))  # print(49 ** 0.5)

print()

print(math.pi)
print(math.e)
```
6
-5

5
-4

720

2
<class 'int'>

7.0

3.141592653589793
2.718281828459045