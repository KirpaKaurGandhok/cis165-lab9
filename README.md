# Fundamentals_of_Programming - Lab 9: Reverse an Array In Place — Build, Test, and Explain with AI

# Course Section
## CIS-165-B030

## Initial Plan for Reverse Array Program

### reverse_array.cpp
I plan to create an integer array with a size of 9 using a named constant called SIZE. I will then use a for loop and rand() to populate the array with random integer values between 1 & 20. After this, I will display the original array. I will then use another for loop to reverse the array by swapping the values from opposite ends. I will use a temporary variable to store one of the values during each swap. The loop will stop at the midpoint so the array is not reversed twice. Finally, I will display the reversed array.

## Testing the Program

| Program and test | Values used | Expected results | Actual results | Match or correction |
|---|---|---|---|---|
| Reverse — assigned example | [1,4,9,16,9,7,4,9,11] | [11,9,4,7,9,16,9,4,1] | To be recorded | Pending |
| Reverse — even-length array | [1,2,3,4] with SIZE 4 | [4,3,2,1] | To be recorded | Pending |
| Reverse — single-element array | [5] with SIZE 1 | [5] | To be recorded | Pending |
| Reverse — repeated and negative values | [-2,5,-2,8,5] | [5,8,-2,5,-2] | To be recorded | Pending |
| Reverse — final random array | Original randomly generated array | Reverse of the original array | To be recorded | Pending |

## Explaining my code

### How do you pair the left and right indices, and where does your loop stop?
The left index starts at 0 and the right index starts at SIZE - 1. After each swap, the left index increases by 1 and the right index decreases by 1. The loop stops when the left index reaches SIZE / 2. This makes sure that each pair is swapped only once.

### Trace the first two swaps in the nine-element example.
For the original array [1,4,9,16,9,7,4,9,11], the first swap is between the values 1 and 11 at index 0 and index 8. After the first swap, the array becomes [11,4,9,16,9,7,4,9,1].

The second swap is between the values 4 and 9 at index 1 and index 7. After the second swap, the array becomes [11,9,9,16,9,7,4,4,1].

### How is changing the array different from printing it backward?
Changing the array means actually swapping the values stored in the original array. Printing it backward would only display the values in reverse order without changing the original array. My program changes the original array by using a temporary variable and a for loop.

### How did you check odd length, even length, and a single-element array?
I used a nine-element array to check an odd-length array, a four-element array to check an even-length array, and a one-element array to check that no swaps are needed. I also used an array containing repeated and negative values to make sure the reversal works with different integer values.

## Compiling & Running the Program

### reverse_array.cpp

#### to compile
g++ -std=c++17 -Wall -Wextra reverse_array.cpp -o reverse_array

#### to run
./reverse_array

# I restored the original random array population, SIZE value, and random-value range in reverse_array.cpp before my final upload.
