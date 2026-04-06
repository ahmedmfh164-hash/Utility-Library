# Utility-Library

# C++ Utility Library – clsUtil

## Overview

`clsUtil` is a **C++ utility helper class** that provides many common functions frequently needed in programming projects.

The library includes tools for:

* Random number generation
* Random characters and word generation
* License-style key generation
* Array manipulation
* Value swapping
* Text encryption and decryption
* Number to English text conversion
* Console color control (Windows)

This utility class helps reduce repetitive code and makes programs easier to maintain.

---

# Project Structure

```
Project
│
├── clsUtil.h        # Utility class implementation
├── clsDate.h        # Date class (used for swapping dates)
├── clsString.h      # String helper class
├── main.cpp         # Example usage of clsUtil
│
└── README.md
```

---

# Features

## Random Numbers

Generate random numbers within a range.

```cpp
clsUtil::Srand();
cout << clsUtil::RandomNumbers(1, 10);
```

---

## Random Characters

Supports multiple character types:

| Type             | Description |
| ---------------- | ----------- |
| SmallLetter      | a-z         |
| CapitalLetter    | A-Z         |
| Digit            | 0-9         |
| SpecialCharacter | Symbols     |
| MixChars         | Combination |

Example:

```cpp
char c = clsUtil::GetRandomCharacter(clsUtil::CapitalLetter);
```

---

## Random Word Generator

Generate words with random characters.

```cpp
string word = clsUtil::GenerateWord(clsUtil::MixChars,8);
```

Example Output

```
A8kLm92P
```

---

## License Key Generator

Generate keys similar to software activation keys.

Example Format

```
ABCD-EFGH-IJKL-MNOP
```

Example:

```cpp
string key = clsUtil::GenerateKey(4,clsUtil::MixChars);
```

Generate multiple keys:

```cpp
clsUtil::GenerateKeys(10,clsUtil::MixChars);
```

---

## Array Shuffle

Randomly shuffle array elements.

```cpp
int arr[5]={1,2,3,4,5};

clsUtil::ShuffleArray(arr,5);
```

---

## Fill Arrays with Random Data

### Random Numbers

```cpp
clsUtil::FillArrayWithRandomNumbers(arr,5);
```

### Random Words

```cpp
clsUtil::FillArrayWithRandomWords(arr,clsUtil::MixChars,5);
```

### Random Keys

```cpp
clsUtil::FillArrayWithRandomKeys(arr,5,clsUtil::MixChars,4);
```

---

## Swap Function

Supports multiple data types.

Supported types:

* int
* double
* bool
* char
* string
* clsDate

Example:

```cpp
int x=10;
int y=20;

clsUtil::Swap(x,y);
```

Output

```
20 10
```

---

## Number to English Text

Convert numbers into words.

Example:

```cpp
cout << clsUtil::NumberToText(125);
```

Output

```
One Hundred Twenty Five
```

---

## Text Encryption / Decryption

Uses simple character shifting.

```cpp
string text="Hello";

string encrypted=clsUtil::EncryptText(text,2);
string decrypted=clsUtil::DecryptText(encrypted,2);
```

---

## Console Text Color (Windows)

Change console output color.

```cpp
clsUtil::SetColor(4);
```

---

# Example Output

```
Random Number : 7
Random Character : M
Random Word : k9PqT4Xz

Generated Keys
Key [1] : A3DF-KP2L-9ASD-QWE1
Key [2] : 4KDF-9LPS-QWER-ASD3
```

---

# Requirements

* C++17 or later
* Windows OS (for console color support)
* Standard libraries:

  * iostream
  * string
  * vector
  * cstdlib
  * ctime

---

# Future Improvements

Possible future improvements include:

* Template-based swap functions
* Modern C++ random library (`<random>`)
* Better encryption algorithm
* Cross-platform console color support
* Unit testing

---

# Author

Ahmed Mohamed 
