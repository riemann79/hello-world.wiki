# Matrix representation using a unidimensional array

Given a matrix M with m rows and n columns, we can reference any element of the matrix using two indices i and j for the rows and columns of the matrix, respectively.

For example, the notation M[i][j] represents the element at row i, column j. A matrix can be accessed with a bi-dimensional array if a programming language supports multidimensional arrays.

However, it's possible to access the elements of the matrix by using a single index idx, thus representing the matrix as a unidimensional array. All we need is some logic to convert the index idx to the couple (i, j) of row and column indices and, vice versa, some logic to go from (i, j) to idx.

It turns out that the logic is simple. Let m,n be the number of rows and columns, respectively. Indices are zero-based.

    function getIdx(i, j) {
        return i * n + j;
    }

    function getRowAndCol(idx) {
        return [
            Math.floor(idx / n),
            idx % n
        ];
    }
        