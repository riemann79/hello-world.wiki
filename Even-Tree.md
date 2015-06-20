#Even Tree

You are given a tree (a simple connected graph with no cycles). You have to remove as many edges from the tree as possible to obtain a forest with the condition that : Each connected component of the forest should contain an even number of vertices.

To accomplish this, you will remove some edges from the tree. Find out the number of removed edges.

**Input Format**

The first line of input contains two integers N and M. N is the number of vertices and M is the number of edges. 
The next M lines contain two integers ui and vi which specifies an edge of the tree. (1-based index)

**Output Format**

Print the answer, a single integer.

**Constraints**

2 <= N <= 100.

Note: The tree in the input will be such that it can always be decomposed into components containing even number of nodes.    

##Solution 1

The tree is encoded in an array such that idx --- arr[idx] is an edge connecting the vertices idx and arr[idx]. Therefore idx and arr[idx] are in a parent-child relationship. If idx == arr[idx], then idx is a root node.

At each pass, the algorithm removes an edge by setting arr[i] == i. Then, it counts the number of nodes in each component by following the parent-child relationship until the root node is found. If the number of nodes in each component is odd, the edge is added back to the tree.

    var fs = require("fs");
     
    fs.readFile("data.txt", "utf8", function(err, input) {
        if (err) {
            throw err;
        }
    
        var lines = input.split('\n');
        var nm = lines[0].split(' ');
        console.log('Tree has ' + nm[0] + ' vertices and ' + nm[1] + ' edges.');
    
        var arr = [];
    
        for(var k = 0; k < nm[0]; k++) {
            arr[k] = 0;
        }
    
        for(var j = 1; j < lines.length; j++) {
            var pc = lines[j].split(' ');
            var parent = parseInt(pc[0]);
            arr[parent-1] = parseInt(pc[1]) - 1;
        }
    
        function count(arr) {
            var c = [];
    
            for(var j = 0; j < arr.length; j++) {
                c[j] = 0;
            }
    
            for (var i = 0; i < arr.length; i++) {
                var p = arr[i];
    
                while (p !== arr[p]) {
                    p = arr[p];
                }
    
                c[p] += 1;
            }
    
            return c;
        }
    
        function test(arr) {
            for(var i = 0; i < arr.length; i++) {
                if(arr[i] % 2 !== 0) {
                    return false;
                }
            }
    
            return true;
        }
    
        var nEdgesRemoved = 0;
    
        for(var i = 0; i < arr.length; i++) {
    
            // Remove an edge from the tree
            var prev = arr[i];
            arr[i] = i;
    
            // Count the number of nodes in each component
            var c = count(arr);
    
            if(test(c) === false) {
                arr[i] = prev;
            }
            else {
                nEdgesRemoved++;
            }
        }
    
        console.log(nEdgesRemoved - 1);
        console.log(arr);
    });