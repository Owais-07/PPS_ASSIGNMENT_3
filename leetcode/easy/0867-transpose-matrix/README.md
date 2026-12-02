# Transpose Matrix

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given a 2D integer array `matrix`, return  *the  **transpose**  of*  `matrix`.

The  **transpose**  of a matrix is the matrix flipped over its main diagonal, switching the matrix's row and column indices.

 

Original
C
 **Example 1:** 

```
Input:int* matrix[] = {(int[]){1, 2, 3}, (int[]){4, 5, 6}, (int[]){7, 8, 9}};
int matrixSize = 3;
int matrixColSize[] = {3, 3, 3};Output: [[1,4,7],[2,5,8],[3,6,9]]

```

 **Example 2:** 

```
Input:int* matrix[] = {(int[]){1, 2, 3}, (int[]){4, 5, 6}};
int matrixSize = 2;
int matrixColSize[] = {3, 3};Output: [[1,4],[2,5],[3,6]]

```

 

 **Constraints:** 

- m == matrix.length
- n == matrix[i].length
- 1 <= m, n <= 1000
- 1 <= m * n <= 105
- -109 <= matrix[i][j] <= 109

## Solution

**Language:** C  
**Runtime:** 0 ms (beats 100.00%)  
**Memory:** 15.8 MB (beats 90.05%)  
**Submitted:** 2026-12-02T17:54:06.577Z  

```c
int** transpose(int** matrix, int matrixSize, int* matrixColSize,
                int* returnSize, int** returnColumnSizes) {

    int rows = matrixSize;
    int cols = matrixColSize[0];

    // Allocate memory for transposed matrix
    int** result = (int**)malloc(cols * sizeof(int*));

    *returnColumnSizes = (int*)malloc(cols * sizeof(int));

    // Allocate each row
    for (int i = 0; i < cols; i++) {
        result[i] = (int*)malloc(rows * sizeof(int));
        (*returnColumnSizes)[i] = rows;
    }

    // Transpose the matrix
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            result[j][i] = matrix[i][j];
        }
    }

    *returnSize = cols;

    return result;
}

```

---

[View on LeetCode](https://leetcode.com/problems/transpose-matrix/)