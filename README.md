# Sorting Algorithms Benchmark

A C++ command-line lab for comparing 12 sorting implementations. Run one algorithm on a file or generated input, or compare two algorithms on the same input using elapsed time and comparison counts.

![Verified quick-sort and merge-sort benchmark on 1,000 generated integers](docs/images/demo.png)

[Lab handout (PDF)](RESOURCE/lab03.pdf) · [Course report (PDF)](RESOURCE/Report.pdf)

## Tech Stack

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white">
  <img alt="GCC" src="https://img.shields.io/badge/GCC-A42E2B?style=for-the-badge&amp;logo=gnu&amp;logoColor=white">
</p>

## Build and run

From the repository root, create a scratch directory for the generated input and benchmark artifacts:

~~~sh
demo_dir=$(mktemp -d)
mkdir -p "$demo_dir/RESOURCE"
c++ -std=c++17 SOURCE/Algorithms/source/*.cpp SOURCE/Others/source/*.cpp -o "$demo_dir/sorting"
cd "$demo_dir"
./sorting -a merge-sort 1000 -rand -both
./sorting -c quick-sort merge-sort 1000 -rand
~~~

- `-a` runs one algorithm. Choose `-time`, `-comp`, or `-both`.
- `-c` compares two algorithms. Use `-rand`, `-sorted`, `-rev`, or `-nsorted` for generated input.
- `-experiment` runs the full benchmark across input orders and larger sizes and writes CSV files under `RESOURCE/`.

The figure shows one local run. Timings vary by machine, compiler, and input.

[Sorting implementations](SOURCE/Algorithms/source/) · [CLI modes](SOURCE/Others/source/commandLine.cpp) · [Comparison counters and reporting](SOURCE/Others/source/sortExperiment.cpp)
