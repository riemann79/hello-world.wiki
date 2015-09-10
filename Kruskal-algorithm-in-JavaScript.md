An implementation of the Kruskal algorithm in JavaScript, together with the implementation of the Union-Find and Priority queue data structures.

The following code solves the HackerRank's problem reported at https://www.hackerrank.com/challenges/kruskalmstrsub

    // Union-Find
    var a = [];
    var sz = [];

    function find(x) {
        var p = a[x];

        while(p != a[p]) {
            p = a[p];
        }

        return p;
    }

    function union(p, q) {
        // weighted quick-union
        var i = find(p);
        var j = find(q);

        if(i === j) return;

        if(sz[i] < sz[j]) {
            a[i] = j;
            sz[j] += sz[i];
        }
        else {
            a[j] = i;
            sz[i] += sz[j];
        }
    }

    function connected(p, q) {
        return find(p) === find(q);
    }

    // Priority queue
    var heap = {
        h: [undefined],
        insert: function(e) {
            this.h.push(e);
            this.swim(this.h.length-1);
            //console.log(this.h);
        },
        swim: function(idx) {
            var p = Math.floor(idx/2);

            while(p > 0 && this.less(idx, p)) {
                var tmp = this.h[p];
                this.h[p] = this.h[idx];
                this.h[idx] = tmp;
                idx = p;
                p = Math.floor(p/2);
            }
        },
        sink: function(idx) {

            while(2*idx <= this.h.length - 1) {
                var j = 2*idx;
                if(j < this.h.length - 1 && this.less(j+1, j)) j++;

                if(this.less(j, idx)) {
                    var tmp = this.h[j];
                    this.h[j] = this.h[idx];
                    this.h[idx] = tmp;
                }
                else break;

                idx = j;
            }
        },
        del_min: function() {
            var min = this.h.splice(1, 1),
                last = this.h.pop();

            this.h.splice(1, 0, last);
            this.sink(1);
            //console.log(this.h);
            return min[0];
        },
        sort: function() {
            var sorted = [];

            while(this.h.length > 1) {
                sorted.push(this.del_min());
            }

            return sorted;
        },
        empty: function() {
            return this.h.length === 1;
        },
        less:function(a, b) {
            return this.h[a].w < this.h[b].w;
        }
    };

    // Graph
    var graph = {
        nedges: 0,
        nvertices: 0,
        edges: {},
        insertEdge: function(x,y,w,directed) {
            var e = {x:x, y:y, w:w},
                edges = this.edges[x]||[];

            edges.push(e);
            this.edges[x] = edges;

            if(directed) {
                this.nedges++
            }
            else {
                this.insertEdge(y,x,w,true);
            }
        }
    };

    var parent = {},
        sum = 0;

    // Kruskal
    function kruskal(s) {
        parent[s] = null;

        while(heap.empty() === false) {
            var e = heap.del_min();

            if(connected(e.x-1, e.y-1) === false) {
                parent[e.y] = e.x;
                union(e.x-1, e.y-1);
                sum += e.w;
            }
        }
    }