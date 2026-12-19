## Bavana G (26018123)

# 1. Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
```py
a=int(input())
if a%2==0:
    print("EVEN")
else:
    print("ODD")
```
## Output
<img width="887" height="97" alt="image" src="https://github.com/user-attachments/assets/363b15f0-ea8e-4f9d-b412-6a6e0e0c0e8f" />

<img width="917" height="81" alt="image" src="https://github.com/user-attachments/assets/9c1268e8-fb5b-4be6-8fa2-c66351461995" />



## Result
Successfully wrote a Python program to check whether the given number is **even** or **odd** using `if...else` statements.


# 2. Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
```py
a=0==True
b=False==False 
c=True+True
d=False+9
print("a is",a)
print("b is",b)
print("c:",c)
print("d:",d)
```
## Output

<img width="842" height="122" alt="image" src="https://github.com/user-attachments/assets/c5016ef0-3d70-43ac-9f9f-949064a8d434" />

## Result
Successfully wrote a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.


# 3. Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## 🧾 Program
```py
x='T'
y='a'
print(x)
print(y)
```
## Output

<img width="772" height="62" alt="image" src="https://github.com/user-attachments/assets/332942c4-5be2-4083-afab-84203cdbaf18" />

## Result
Successfully wrote a Python program that prints the characters `'T'` and `'a'` using character literals.

# 4. Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```py
a=int(input())
b=int(input())
x=complex(a,b)
print(x)
print(float(x.real))
print(float(x.imag))
```
## Output
<img width="857" height="166" alt="image" src="https://github.com/user-attachments/assets/8b3dfb5f-67d5-4ed4-a142-b2639af12262" />

## Result
Successfully wrote a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.


# 5. Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
```py
men_stepped_on_the_moon=int(input())
print(men_stepped_on_the_moon)
```
## Output

<img width="842" height="75" alt="image" src="https://github.com/user-attachments/assets/bc0cc467-78d9-44cb-aece-ecc58df4376f" />



## Result
Successfully wrote a Python program to read a string from the user and then print it.
