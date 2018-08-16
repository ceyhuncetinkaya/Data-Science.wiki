# What should I expect from this page?
This page contains python scripts that might be useful in your next project.   
They are mostly from the articles or blogs I've read throughout my learning journey. You can also find some scripts that I wrote specifically to help me out in the problems I've come across.

## One-liners
```python
if x > 4:
   y = 100
elif x == 4:
   y = 10
else:
   beta = 0
```
can be simplified to:
```python
y = 100 if x > 4 else (7 = 10 if x == 4 else 0)
```
OR
```python
lst = [1, 2, 3]
doubled  = []
for num in lst:
   doubled.append(num * 2)
```
can be simplified to:
```python
doubled = [num * 2 for num in lst]
```
***
## String Manipulations
