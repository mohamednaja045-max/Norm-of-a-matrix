# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:
```Python
# Register No: mohamed naja.H
# Developed By: 26018381
```
# 1-Norm of a Matrix
```
Developed by: Mohamed Naja.H
RegisterNumber: 26018381
```

import ast

matrix = ast.literal_eval(input())

a = len(matrix)

b = len(matrix[0])

norm = 0

for j in range(b):
    total = 0
    for i in range(a):
        total = total + abs(matrix[i][j])
    
    if total > norm:
	
        norm = total

print("{:.2f}".format(norm))



# 2-Norm of a Matrix
```
Developed by: Mohamed Naja.H
RegisterNumber: 26018381
```

import ast, math

A = ast.literal_eval(input())
n = len(A[0])
v = [1.0] * n

for _ in range(1000):
    w = [sum(A[k][i]*A[k][j]*v[j] for k in range(len(A)) for j in range(n)) for i in range(n)]
    s = math.sqrt(sum(x*x for x in w))
    v = [x/s for x in w]
 
r = math.sqrt(sum(sum(A[k][i]*v[i] for i in range(n))**2 for k in range(len(A))))
print(f"{r:.2f}")



# Infinity Norm of a Matrix
```
Developed by: Mohamed Naja.H
RegisterNumber: 26018381
```

import ast, math

A = ast.literal_eval(input())
n = len(A[0])
v = [1.0] * n

for _ in range(1000):
    w = [sum(A[k][i]*A[k][j]*v[j] for k in range(len(A)) for j in range(n)) for i in range(n)]
    s = math.sqrt(sum(x*x for x in w))
    v = [x/s for x in w]
 
r = math.sqrt(sum(sum(A[k][i]*v[i] for i in range(n))**2 for k in range(len(A))))
print(f"{r:.2f}")





## Output:
### 1-Norm of a Matrix
<img width="1231" height="787" alt="Screenshot 2026-12-02 180136 maths exp 7,,1" src="https://github.com/user-attachments/assets/65c037a7-b130-438d-a374-8e5a74260984" />


### 2-Norm of a Matrix
<img width="1232" height="806" alt="Screenshot 2026-12-02 180211 maths exp 7,, 2" src="https://github.com/user-attachments/assets/456a04a5-369c-49a5-8c08-18c6f5b4377c" />


### Infinity Norm of a Matrix
<img width="1237" height="782" alt="Screenshot 2026-12-02 175923 maths exp 7, 3" src="https://github.com/user-attachments/assets/7759a82a-212a-4f51-b6d5-bc3b4a037b34" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
