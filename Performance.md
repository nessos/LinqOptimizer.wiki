This page demonstrates the performance of LinqOptimizer in C# and F# compared to the Linq and F# Seq implementations respectively. In the benchmarks we used :
* The `CLR/.NET 4.5.1` version on a Windows Server 2012 R2 machine.
* The `Mono JIT compiler 3.0.4` on a openSUSE 12.3 machine using the _sgen_ garbage collector.
* The machine used is a Windows Azure VM of _Extra Large_ size (8 cores, 14GB memory).
* The `LinqOptimizer 0.4.8` development version.

In the following benchmarks we compare:
* The sequential/parallel Linq implementation in C#, with the sequential/parallel LinqOptimizer implementation.
* The sequential F# Seq implementation with the sequential LingOptimizer F# implementation, and the PLinq in F# with the parallel LinqOptimizer F#.

The source code of the benchmarks can be found in the _[benchmarks](https://github.com/palladin/LinqOptimizer/tree/benchmarks)_ branch.

## Benchmarks description
* **Sum**. Compute the sum 200,000,000 random floating point values.
* **Sum of squares**. Compute the sum the squares of 200,000,000 random floating point values.
* **Cartesian product**. Compute the cartesian product of 20,000,000 * 20 random floating point values.
* **Group by**. Group 20,000,000 numbers into 200,000 groups and return the number of values that belong to each group.
* **Pythagorean triples**. Compute the number of Pythegorean triples bellow 1,000.

## Benchmarks
![](images/cs-sum.png)
![](images/cs-ssq.png)
![](images/cs-cart.png)
![](images/cs-group.png)
![](images/cs-pyth.png)
![](images/fs-sum.png)
![](images/fs-ssq.png)
![](images/fs-cart.png)
![](images/fs-group.png)
![](images/fs-pyth.png)

## Notes
\* The sequential Linq GroupBy test in mono failed to complete in reasonable time.

\** The LinqOptimizer Pythagorean test in F# is slower than the Seq/PLinq equivalent due to the fact that some F# lambdas are not optimized in this version.