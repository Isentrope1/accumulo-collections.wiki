# Accumulo Collections Performance Benchmarks

There is code to benchmark AccumuloSortedMap reads and writes against raw Accumulo reads and writes in [Benchmarks.benchmark()](https://github.com/isentropy/accumulo-collections/blob/master/src/test/java/com/isentropy/accumulo/test/Benchmark.java#L96). It will create and delete tables used for read and write tests, and compare AccumuloSortedMap operations (get and put) to equivalent gets and puts using the Accumulo API ("raw").  We've benchmarked AccumuloSortedMap in MiniAccumulo and MicroAccumulo, but have yet to benchmark AccumuloSortedMap on a high performance Accumulo cluster. If would like to share your benchmarks, please email them to jwolff@isentropy.com.

## Preliminary Results
### MiniAccumulo 10 x 999 key reads/writes
[MiniAccumulo](https://accumulo.apache.org/1.4/user_manual/Development_Clients.html#a-idminiaccumuloclustera-mini-accumulo-cluster) is brually slow, but supposed to approximate real Accumulo better than MockAccumulo.

    AccumuloSortedMap_read
    stddev = 402.20 milliseconds
    median = 1432.86 milliseconds
    AccumuloSortedMap_write_batched
    stddev = 408.21 milliseconds
    median = 1522.01 milliseconds
    AccumuloSortedMap_write_unbatched
    stddev = 914.29 milliseconds
    median = 2124.70 milliseconds
    raw_read
    stddev = 672.65 milliseconds
    median = 1421.03 milliseconds
    raw_write_batched
    stddev = 369.43 milliseconds
    median = 1520.50 milliseconds
    raw_write_unbatched
    stddev = 445.16 milliseconds
    median = 1859.23 milliseconds
