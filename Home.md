# Project Euler Problem 8

The first implementation extracts a substring of the desired length starting from the current position in the string. The program loops the characters in the substring, converts them to integers and computes the product of the integers. The result is the maximum product.

    var max = 0;
    var winLength = 3;
    var str = data.replace(/\n/g, "");

    for(var i = 0; i < str.length - winLength; i++) {
        var pattern = str.substr(i, winLength);
        var prod = 1;

        for(var j = 0; j < pattern.length; j++) {

            prod = prod * parseInt(pattern[j]);
        }

        if(prod > max) {
            max = prod;
        }
    }