Completed testing comparator functions on how long it takes to complete. Each function was tested on 3 types of lookup columns:
1. Suppliers: Single lookup column.
1. Test Groups: Multiple lookup columns with duplicates.
1. Parameters: Multiple lookup columns without duplicates.

Excel files used has roughly 42,000 rows and 47,000 rows.

* A) Fastest function takes milliseconds to complete. From fastest to slowest: Suppliers (130 ms), Parameters (230 ms), Test Groups (330 ms).
    * Note: [BSOD issue](https://github.com/denqiu/py-excel-comparator/issues/31)
* B) Fast function takes a few minutes to complete. From fastest to slowest: Suppliers (1 min), Test Groups (4 min), Parameters (5 min).
* C) Slow pandas function can take from a few minutes to roughly half an hour to complete. From fastest to slowest: Suppliers (4 min), Test Groups (17-18 min), Parameters (20-25 min).
* D) Slow json function takes roughly 15-18 minutes to complete. It's fairly consistent across all 3 types of lookup columns.

<pre>
Timer: 1.0278260000050068
Staging Export 1: 'fastest_sql_vectorized' compared 'Supplier Conclusion' in 0.12865009997040033 seconds.
Timer: 1.1531916999956593
Staging Export 2: 'fastest_sql_vectorized' compared 'Supplier Conclusion' in 0.12474430003203452 seconds.
Timer: 1.3828132000053301
Staging Export 1: 'fastest_sql_vectorized' compared 'Parameter Conclusion' in 0.22904509992804378 seconds.
Timer: 1.612188099999912
Staging Export 2: 'fastest_sql_vectorized' compared 'Parameter Conclusion' in 0.22878929995931685 seconds.
Timer: 1.943491299985908
Staging Export 1: 'fastest_sql_vectorized' compared 'Test Group Conclusion' in 0.33075670001562685 seconds.
Timer: 2.268787099979818
Staging Export 2: 'fastest_sql_vectorized' compared 'Test Group Conclusion' in 0.3247282000957057 seconds.
Timer: 71.26875480008312
Staging Export 1: 'fast_manual_vectorized' compared 'Supplier Conclusion' in 68.999350600061 seconds.
Timer: 139.6727257000748
Staging Export 2: 'fast_manual_vectorized' compared 'Supplier Conclusion' in 68.40327320003416 seconds.
Timer: 487.68130290007684
Staging Export 1: 'fast_manual_vectorized' compared 'Parameter Conclusion' in 348.00788509997074 seconds.
Timer: 816.4050959000597
Staging Export 2: 'fast_manual_vectorized' compared 'Parameter Conclusion' in 328.72292520001065 seconds.
Timer: 1081.651342600002
Staging Export 1: 'fast_manual_vectorized' compared 'Test Group Conclusion' in 265.245372400037 seconds.
Timer: 1347.043255800032
Staging Export 2: 'fast_manual_vectorized' compared 'Test Group Conclusion' in 265.39106890000403 seconds.
Timer: 1606.9226221999852
Staging Export 1: 'slow_pandas' compared 'Supplier Conclusion' in 259.8786049000919 seconds.
Timer: 1875.53673729999
Staging Export 2: 'slow_pandas' compared 'Supplier Conclusion' in 268.61345320008695 seconds.
Timer: 3148.3449660000624
Staging Export 1: 'slow_pandas' compared 'Parameter Conclusion' in 1272.8075302999932 seconds.
Timer: 4589.374718100065
Staging Export 2: 'slow_pandas' compared 'Parameter Conclusion' in 1441.0290064000292 seconds.
Timer: 5698.0853381000925
Staging Export 1: 'slow_pandas' compared 'Test Group Conclusion' in 1108.7097984000575 seconds.
Timer: 6831.219202400069
Staging Export 2: 'slow_pandas' compared 'Test Group Conclusion' in 1133.1328443000093 seconds.
Timer: 7776.147306500003
Staging Export 1: 'slow_json' compared 'Supplier Conclusion' in 944.9263834999874 seconds.
Timer: 8577.770578399999
Staging Export 2: 'slow_json' compared 'Supplier Conclusion' in 801.6222478999989 seconds.
Timer: 9430.661169600091
Staging Export 1: 'slow_json' compared 'Parameter Conclusion' in 852.8896244000643 seconds.
Timer: 10288.37161979999
Staging Export 2: 'slow_json' compared 'Parameter Conclusion' in 857.7094525999855 seconds.
Timer: 11151.932173600071
Staging Export 1: 'slow_json' compared 'Test Group Conclusion' in 863.5597219000338 seconds.
Timer: 12288.99525320006
Staging Export 2: 'slow_json' compared 'Test Group Conclusion' in 1137.0618762999075 seconds.
</pre>