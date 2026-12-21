## EX 12:Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(f"The original list is: {items}")
print(f"The words that do not contain the letter 'e' are: {l1}")
```
## Output

<img width="925" height="252" alt="image" src="https://github.com/user-attachments/assets/45b3d738-cc0f-44ac-9fc6-2edb01327a99" />


## Result
Thus, the Python program to filter and display words that do not contain the letter 'e' using regular expressions was successfully implemented and executed, and the output was verified.



## Result
Thus, the Python program to check the presence of elements 'n' and 8 in a tuple using the in operator was successfully implemented and executed, and 
