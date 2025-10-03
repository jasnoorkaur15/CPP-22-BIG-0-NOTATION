# CPP-22-BIG-0-NOTATION# Report on Big-O Notation

## Introduction

Algorithms are step-by-step procedures to solve problems.

Algorithm analysis is evaluating their efficiency in terms of time and space:

Time Complexity: How fast an algorithm runs.

Space Complexity: How much memory it uses.

Big O notation is the standard way to express these complexities.

## Importance of Algorithm Analysis

Predict performance for large input sizes.

Compare algorithms to choose the best.

Identify bottlenecks in programs.

Ensure scalability for real-world data.

Analogy: If you’re planning a road trip, algorithm analysis tells you if your route will take 10 minutes or 10 hours as traffic increases.

## Key Types of Analysis
| **Type**         | **Description**                 | **Example**                                |
| ---------------- | ------------------------------- | ------------------------------------------ |
| Time Complexity  | Measures running time.          | Sorting a list of 1000 numbers.            |
| Space Complexity | Measures extra memory used.     | Storing intermediate results in recursion. |
| Worst-case       | Maximum time for any input.     | Searching last element in an array.        |
| Best-case        | Minimum time for any input.     | Searching first element in an array.       |
| Average-case     | Expected time for random input. | Searching random element in array.         |

## 4. Big O Notation

Big O describes growth rate of an algorithm.

Ignores constants and lower-order terms.

Formal Definition:

f(n) = O(g(n)) means that for large n, f(n) grows at most like g(n) up to a constant factor.

## Common Big O Complexities

| **Complexity** | **Name**     | **Example**           | **Description**                      |
| -------------- | ------------ | --------------------- | ------------------------------------ |
| O(1)           | Constant     | Access array[0]       | Time does not change with input size |
| O(log n)       | Logarithmic  | Binary Search         | Reduces problem by half each step    |
| O(n)           | Linear       | Linear Search         | Time grows directly with input size  |
| O(n log n)     | Linearithmic | Merge Sort            | Efficient for large data             |
| O(n²)          | Quadratic    | Bubble Sort           | Nested loops over input              |
| O(n³)          | Cubic        | Matrix multiplication | Triple nested loops                  |
| O(2^n)         | Exponential  | Recursive Fibonacci   | Doubles with each input increment    |
| O(n!)          | Factorial    | Brute-force TSP       | Extremely slow for large n           |

## Real-Life Analogies for Big O
| **Complexity** | **Analogy**                                                   |
| -------------- | ------------------------------------------------------------- |
| O(1)           | Picking one book from a shelf                                 |
| O(log n)       | Guessing a number in a 1–100 game using yes/no questions      |
| O(n)           | Checking each book in a shelf one by one                      |
| O(n log n)     | Sorting books efficiently using a smart method                |
| O(n²)          | Comparing every book with every other book                    |
| O(2^n)         | Flipping all possible combinations of a light switch sequence |
| O(n!)          | Trying every seating arrangement at a dinner party            |

## Examples of Algorithms
### O(1) – Constant
```
int getFirstElement(int arr[], int n) { return arr[0]; }
```
Accessing one element, time doesn’t depend on n.

### O(n) – Linear
```
int sumArray(int arr[], int n) {
    int sum = 0;
    for(int i = 0; i < n; i++)
        sum += arr[i];
    return sum;
}
```
Goes through each element once → linear growth.

### O(n²) – Quadratic
```
void printPairs(int arr[], int n) {
    for(int i = 0; i < n; i++)
        for(int j = 0; j < n; j++)
            cout << arr[i] << "," << arr[j] << endl;
}
```
Nested loops → time grows as n².

### O(log n) – Logarithmic
```
int binarySearch(int arr[], int n, int key) {
    int left = 0, right = n-1;
    while(left <= right) {
        int mid = left + (right-left)/2;
        if(arr[mid] == key) return mid;
        else if(arr[mid] < key) left = mid+1;
        else right = mid-1;
    }
    return -1;
}
```
Halves the search space each step → logarithmic growth.

## Space Complexity Examples
| **Algorithm**       | **Space Complexity** | **Reason**                           |
| ------------------- | -------------------- | ------------------------------------ |
| Iterative sum       | O(1)                 | Only uses sum variable               |
| Recursive factorial | O(n)                 | Recursion stack of n calls           |
| Merge Sort          | O(n)                 | Requires temporary array for merging |

## Comparing Growth Rates
| **Complexity** | **n=10** | **n=100**       | **n=1000** | **Observation**       |
| -------------- | -------- | --------------- | ---------- | --------------------- |
| O(1)           | 1        | 1               | 1          | Constant              |
| O(log n)       | 3        | 7               | 10         | Slow growth           |
| O(n)           | 10       | 100             | 1000       | Linear growth         |
| O(n log n)     | 33       | 664             | 9960       | Efficient for large n |
| O(n²)          | 100      | 10000           | 1000000    | Becomes slow quickly  |
| O(2^n)         | 1024     | 1.27e30         | Huge       | Impractical           |
| O(n!)          | 3.63e6   | Extremely large | Impossible | Very slow             |

 ## Common Mistakes

Ignoring worst-case → can mislead performance expectation.

Counting constants → Big O ignores them.

Assuming nested loops always mean O(n²) → depends on loop ranges.

Not considering recursion → can increase space complexity.

## Beyond Big O – Other Notations
Big O (O) is worst-case, but there are other notations too:
| **Notation**      | **Meaning**                | **Example**                                |
| ----------------- | -------------------------- | ------------------------------------------ |
| **Big O (O)**     | Upper bound (worst-case)   | Linear search → O(n)                       |
| **Big Omega (Ω)** | Lower bound (best-case)    | Linear search → Ω(1) (if element is first) |
| **Big Theta (Θ)** | Tight bound (average-case) | Linear search → Θ(n)                       |

## Amortized Analysis

Sometimes, single operations may seem costly, but on average, they are cheap.

Example: Dynamic Array Resizing

When an array doubles its size after filling up:

Single resize = O(n)

But over many insertions, average = O(1) (amortized).

### Used in: Vectors (C++ STL), ArrayList (Java), Hash tables.

## Case Studies of Famous Algorithms
### Searching
| Algorithm     | Best-case | Worst-case | Average-case |
| ------------- | --------- | ---------- | ------------ |
| Linear Search | O(1)      | O(n)       | O(n)         |
| Binary Search | O(1)      | O(log n)   | O(log n)     |

## Sorting
| Algorithm      | Best       | Worst      | Average    | Notes                      |
| -------------- | ---------- | ---------- | ---------- | -------------------------- |
| Bubble Sort    | O(n)       | O(n²)      | O(n²)      | Educational, not practical |
| Insertion Sort | O(n)       | O(n²)      | O(n²)      | Good for small data        |
| Merge Sort     | O(n log n) | O(n log n) | O(n log n) | Stable, predictable        |
| Quick Sort     | O(n log n) | O(n²)      | O(n log n) | Fast in practice           |
| Heap Sort      | O(n log n) | O(n log n) | O(n log n) | Memory efficient           |

## How to Estimate Time Complexity of Code

### Steps:

Count loops:

One loop → O(n)

Two nested loops → O(n²)

Logarithmic loop (halves input each time) → O(log n)

Check recursion:

T(n) = T(n-1) + O(1) → O(n)

T(n) = 2T(n/2) + O(n) → O(n log n) (Divide & Conquer)

Check input-dependent operations:

If loops depend on n², it’s quadratic.

## Cheat Sheet

O(1): Best – constant

O(log n): Very efficient

O(n): Okay for small to medium datasets

O(n log n): Ideal for sorting/searching large data

O(n²), O(n³): Only okay for small n

O(2^n), O(n!): Avoid unless unavoidable (e.g., brute-force AI, cryptography)

## Key Takeaways

 Big O → Worst-case

 Big Ω → Best-case
 
 Big Θ → Average-case
 
 Amortized → Average over multiple operations
 
 Choose the right algorithm for the right problem
 
 Always balance time and space trade-offs
 
 Complexity matters most when n is huge

## Summary

Algorithm analysis is crucial for efficient programs.

Big O notation expresses upper-bound efficiency.

Common complexities: O(1) → O(n!), each with different growth rates.
