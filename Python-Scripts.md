## One-liners
```python
if alpha > 7:
   beta = 999
elif alpha == 7:
   beta = 99
else:
   beta = 0
```
can be simplified to:
```python
beta = 999 if alpha > 7 else (beta = 99 if alpha == 7 else 0)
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
