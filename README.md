# Lab-Exercise---6---Pseudorandom-Number-Generation

## Aim

Implementation of Pseudorandom Number Generation Using Standard library

## Procedure
1.Start the program.

2.Import the required random number generation library.

3.Initialize the random number generator.

4.Specify the range and number of pseudorandom numbers to be generated.

5.Generate pseudorandom numbers using the random number generation function.

6.Display the generated numbers.

7.Verify that the numbers are within the specified range.

8.Stop the program.

## Program
```
 import random

minimum = int(input("Enter minimum value: "))
maximum = int(input("Enter maximum value: "))

numbers = list(range(minimum, maximum + 1))

random.shuffle(numbers)

print("Random numbers between", minimum, "and", maximum, "are:")

for num in numbers:
    print(num, end=" ")
```

## Output
<img width="722" height="262" alt="image" src="https://github.com/user-attachments/assets/4fbefda2-5420-45ec-b58e-be94e0edd034" />

## Result

Thus, the Python program for implementing Pseudorandom Number Generation using the standard library was executed successfully.
