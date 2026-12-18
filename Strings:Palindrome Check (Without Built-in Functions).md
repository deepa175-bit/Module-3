# Strings-Palindrome Check in Python (Without Built-in Functions)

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
text = "google"
rev = text[::-1]

if text == rev:
    print(text, "is a palindrome.")
else:
    print(text, "is not a palindrome.")
```

## Output

<img width="290" height="42" alt="Screenshot 2026-12-18 204835" src="https://github.com/user-attachments/assets/132de62b-a24e-4d73-94f9-f9baf6b49751" />


## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was successfully executed, and the output was verified.

