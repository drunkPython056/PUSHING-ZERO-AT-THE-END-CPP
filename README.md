
## Problem Statement

Write a C++ program that takes a list of integers from the user and moves all the `0`s to the end of the list without changing the relative order of the other (non-zero) elements.


---

## Algorithm

Input of the list using array
for (int i = 0; i < n; i++)
    if (a[i] == 0) 
        for (int j = i; j < 5; j++) {
            a[j] = a[j + 1];
        }
        a[5] = 0;
    
# For displaying 
for (int i = 0; i < n; i++) 
    cout << a[i] << " ";
---

## Features

- Accepts user input.
- Preserves the order of non-zero elements.
- Moves all zeros to the end.
- Simple and efficient implementation.

---

## Time Complexity

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

---

## Technologies Used

- C++
- STL List (`list<int>`)

---

## Learning Outcome

This program demonstrates:
- Working with the C++ STL `list`
- List traversal using iterators
- Basic list manipulation
- Maintaining element order while modifying data
