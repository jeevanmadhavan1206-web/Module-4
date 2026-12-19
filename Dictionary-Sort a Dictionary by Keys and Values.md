# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```my_dict = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

# Sort keys
print("Keys in alphabetical order:")
print(sorted(my_dict.keys()))

# Sort values
print("Values in alphabetical order:")
print(sorted(my_dict.values()))
```
## Sample Output

<img width="357" height="136" alt="image" src="https://github.com/user-attachments/assets/792650c2-64e2-488f-bb94-054460c5c70e" />

## Result

