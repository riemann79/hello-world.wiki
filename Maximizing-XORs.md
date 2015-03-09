The basic approach consists of performing all the XORs and updating the maximum.

    function maxXor(l, r) {

        var max = 0;
        
        for(var i = l; i <= r; i++) {
            for(var j = i + 1; j <= r; j++) {
                var xor = i ^ j;
                
                if(xor > max) {
                    max = xor;
                }
            }
        }
        
        return max;
    }

Improvement based on exiting the inner loop when a local maximum has been found.

    function maxXor(l, r) {

        var last = 0;
        var max = 0;
        
        for(var i = l; i <= r; i++) {
            for(var j = i + 1; j <= r; j++) {
                var xor = i ^ j;
                
                if(xor < last) {
                    // When XOR starts decreasing, local max
                    // has been found.
                    last = 0;
                    break;
                }
                
                last = xor;
                
                if(xor > max) {
                    max = xor;
                }
            }
        }
        
        return max;
    }