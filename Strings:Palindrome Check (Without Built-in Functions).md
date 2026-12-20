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
~~~
str1 = "google"
str2 = str1[::-1]
if str1 == str2:
    print(str1, "is a Palindrome")
else:
    print(str1, "is not a Palindrome")
~~~
## Output
<img width="637" height="110" alt="image" src="https://github.com/user-attachments/assets/d0b0c8b0-3df1-4b3b-8e30-1771d8e08382" />

## Result
Thus, the Python program checks whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.
