# Experimental Evaluation of Sorting Algorithms

An experiment in C that compares classic Bubble Sort, optimized Bubble Sort with early exit, and Merge Sort on random, ascending, and descending arrays.

## Requirements

- Windows
- LLVM-MinGW UCRT with GCC
- PowerShell

## Compilation and Execution

The source file is called `main.c`. Run:

```powershell
.\run_benchmark.ps1
```

Compilation uses `gcc -x c -O2`. Time measurement uses `QueryPerformanceCounter`. Each scenario is executed 30 times. The program computes the mean and the sample standard deviation of the times in milliseconds for each algorithm and input size, including up to 100,000 elements.

## Results

`resultados_benchmark.txt` contains the benchmark results reported in Tables 1–3 of the accompanying article ("Experimental Evaluation of Classic and Optimized Bubble Sort Compared to Merge Sort"). `results.csv` holds the results of the most recent execution; because execution times vary between runs, its values differ from the ones in the article.

## Files

- `main.c`: C implementation and benchmark.
- `run_benchmark.ps1`: compiles and runs the benchmark.
- `resultados_benchmark.txt`: formatted benchmark results matching the article's tables.
- `results.csv`: results of the most recent execution, using `;` as the separator.
