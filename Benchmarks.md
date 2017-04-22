For now I plan to beat these benchmarks taken from https://github.com/src-d/go-kallax

```
BenchmarkKallaxInsertWithRelationships-4   	     300	   4767574 ns/op	   19130 B/op	     441 allocs/op
BenchmarkRawSQLInsertWithRelationships-4   	     300	   4467652 ns/op	    3997 B/op	     114 allocs/op
BenchmarkGORMInsertWithRelationships-4     	     300	   4813566 ns/op	   34550 B/op	     597 allocs/op

BenchmarkKallaxInsert-4                    	     500	   3650913 ns/op	    3569 B/op	      85 allocs/op
BenchmarkRawSQLInsert-4                    	     500	   3530908 ns/op	     901 B/op	      24 allocs/op
BenchmarkGORMInsert-4                      	     300	   3716373 ns/op	    4558 B/op	     104 allocs/op

BenchmarkKallaxQueryRelationships/query-4  	    1000	   1535928 ns/op	   59335 B/op	    1557 allocs/op
BenchmarkRawSQLQueryRelationships/query-4  	      30	  44225743 ns/op	  201288 B/op	    6021 allocs/op
BenchmarkGORMQueryRelationships/query-4    	     300	   4012112 ns/op	 1068887 B/op	   20827 allocs/op

BenchmarkKallaxQuery/query-4               	    3000	    433453 ns/op	   50697 B/op	    1893 allocs/op
BenchmarkRawSQLQuery/query-4               	    5000	    368947 ns/op	   37392 B/op	    1522 allocs/op
BenchmarkGORMQuery/query-4                 	    2000	   1311137 ns/op	  427308 B/op	    7065 allocs/op

PASS
ok  	gopkg.in/src-d/go-kallax.v1/benchmarks	31.313s
```