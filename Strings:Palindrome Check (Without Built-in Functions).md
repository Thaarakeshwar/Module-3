## EX 14:Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
s = "google"

rev = s[::-1]

if s == rev:
    print(f"The string '{s}' is a palindrome")
else:
    print(f"The string '{s}' is not a palindrome")
```
## Output

<img width="926" height="208" alt="image" src="https://github.com/user-attachments/assets/f54c405f-623c-4b4b-b162-b1ce03fdf3ad" />


## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was successfully implemented and executed, and the output was verified.


