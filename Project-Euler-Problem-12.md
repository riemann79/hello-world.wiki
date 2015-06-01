Take a number, P for which you want the factors, a, a1, a2, ..., an. Then if a is a factor, so is P/a. Then, take a1 as the minimal possible next factor where a1 > a. So the next biggest factor to P/a is P/a1.

But P/a1 < P/a if  a1 > a by definition.  So the biggest possible factor after P/a must be smaller than P/a.

    function factorsOfTriang(i) {
        var triang = i * (i+1) / 2;
        var factors = [];
        var to = triang;
        var c = 1;
    
        while(c < to) {
            if(triang % c == 0) {
                var q = triang/c;
                factors.push(c);
                factors.push(q);
                to = q;
            }
    
            c++;
        }
    
        return factors;
    }