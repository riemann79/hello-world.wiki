## First solution ##
The method I found for computing the n-th lexicographical permutation of the first n digits starts by computing the frequencies of change for every digit. For example, if the digits are 0,1,2,3, the frequencies of change are 3!,2!,1!,0!, that is 6,2,1,1. Therefore, the first digit of the first 6 permutations will be 0. The next 6 permutations will have 1 as the first digit, and so on.

To find the i-th digit of the n-th permutation, we divide n by the i-th frequency and take the ceiling as the result R. Then, we move by R in the list of digits. If we encounter a -1 in the list of digits, it doesn't count as a move, so we skip it. The R-th move is the i-th digit of the n-th permutation. At this point, that digit won't appear anymore, therefore we replace it with a -1.

Example: find the 5th permutation of 0,1,2,3

List of digits: 0,1,2,3. Frequencies: 6,2,1,1.

ceil(5/6) = 1 - digit: 0 - list: -1,1,2,3

ceil(5/2) = 3 - digit: 3 - list: -1,1,2,-1

ceil(5/1) = 5 - digit: 1 - list: -1,-1,2,-1

ceil(5/1) = 5 - digit: 2 - list: -1,-1,-1,-1

Therefore, the 5th lexicographic permutation of 0,1,2,3  is 0,3,1,2

    function factorial(n) {
        if(n === 0) {
            return 1;
        }

        return n * factorial(n-1);
    }

    var digits = [0,1,2,3,4,5,6,7,8,9],
        freqs = [],
        nthPerm = [],
        n = 1000000;

    for(var f = 0; f < digits.length; f++) {
        freqs.push(factorial(digits.length - f - 1));
    }

    for(var i = 0; i < freqs.length; i++) {
        var moves = Math.ceil(n/freqs[i]);

        var counter = 0,
            idx = 0,
            k = 0;

        while(counter < moves) {
            idx = k%digits.length;
            k++;

            if(digits[idx] === -1) {
                continue;
            }

            counter++;
        }

        nthPerm.push(digits[idx]);
        digits[idx] = -1;
    }
    console.log(nthPerm.join(""));

## A better algorithm ##
A better algorithm is the following, which is based on quotients and digit elimination.

Let's enumerate the permutations starting with index 0. Then were going to find the permutation with index 999999. The  permutation with index 0 is 0123456789.

We shall also enumerate the digits "available for use" in the same way, i.e. starting with index 0. At the beginning, those digits will be 0123456789 (in that order).

We now write 999999 = 2 * 9! + 274239.
The quotient 2 gives the index (in 0123456789) of the first digit: 2.
Remove that digit from the available digits: 013456789.

Next, we write 274239 = 6 * 8! + 32319.
The quotient 6 again gives the index (now in 013456789) of the second digit: 7.
Remove that digit from the available digits: 01345689.

Continue in this way, dividing by n!, until (including) n=0.
The quotients will be (from the beginning): 2, 6, 6, 2, 5, 1, 2, 1, 1 and 0, giving the digits 2, 7, 8, 3, 9, 1, 5, 4, 6 and 0.

The searched-for permutation thus is: 2783915460.

    function factorial(n) {
        if(n === 0) {
            return 1;
        }

        return n * factorial(n-1);
    }

    var digits = [0,1,2,3,4,5,6,7,8,9],
        n = 1000000,
        r = n - 1,
        nthPerm = [],
        len = digits.length;

    for(var i = 1; i <= len; i++) {
        var f = factorial(len - i);
        var q = Math.floor(r / f);
        r = r % f;
        nthPerm.push(digits[q]);
        digits.splice(q, 1);
    }

    console.log(nthPerm.join(""));
