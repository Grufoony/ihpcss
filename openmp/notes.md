# OpenMP - Lecture Notes
Original code has been taken from [here](https://github.com/capellil/IHPCSS_Introduction_to_OpenMP_CPU_examples).

To compile with OpenMP support, just add the `-fopenmp` flag to your compiler command. For example, if you are using `gcc`, you can compile your code like this:

```bash
gcc -fopenmp -o my_program my_program.c
```

In C (or C++), you can use the `#pragma omp` directive to specify parallel regions in your code. For example, to parallelize a loop, you can use the following syntax:

```c
#pragma omp parallel for
for (int i = 0; i < N; i++) {
    // Your loop code here
}
```

Or you can generalize any piece of code to be executed in parallel by using the `#pragma omp parallel` directive:

```c
#pragma omp parallel
{
    // Your parallel code here
}
```

## Useful functions
Here is a table of some useful OpenMP functions that you can use in your code:

| Function | Description |
|----------|-------------|
| `omp_get_thread_num()` | Returns the thread number within the current team |
| `omp_get_num_threads()` | Returns the number of threads in the current team |
| `omp_get_max_threads()` | Returns the maximum number of threads that can be used |
| `omp_set_num_threads(n)` | Sets the number of threads to use |

Notice that if you call `omp_get_num_threads()` outside of a parallel region, it will always return 1, since there is only one thread executing the code. To get the number of threads in a parallel region, you need to call this function inside a `#pragma omp parallel` block.

## Private and Shared Variables
In OpenMP, variables can be either private or shared. By default, variables declared outside of a parallel region are shared among all threads, while variables declared inside a parallel region are private to each thread. You can also explicitly specify the sharing attributes of variables using the `private` and `shared` clauses in the `#pragma omp parallel` directive. For example:    

```c
#pragma omp parallel private(my_private_var) shared(my_shared_var)
{
    // Your parallel code here
}
```

You can also use the `firstprivate` clause to initialize private variables with the value of a shared variable at the beginning of the parallel region. For example:

```c
int my_shared_var = 10;
#pragma omp parallel firstprivate(my_shared_var)
{
    // Each thread will have its own copy of my_shared_var initialized to 10
}
```

You can also use `default(none)` to force the programmer to explicitly specify the sharing attributes of all variables in a parallel region. This can help prevent accidental sharing of variables and make your code more readable. For example:

```c
int my_private_var = 0;
int my_shared_var = 10;
int my_other_var = 20;
#pragma omp parallel default(none) private(my_private_var) shared(my_shared_var)
{
    // Your parallel code here. my_private_var is private to each thread, my_shared_var is shared among all threads, and my_other_var is not accessible in this parallel region.
}
```

## Master and Single Directives
The `single` directive is used to specify that a block of code should be executed by only one thread in a parallel region. This can be useful for tasks that should not be performed by multiple threads, such as writing to a file or updating a shared variable. For example:

```c
#pragma omp parallel
{
    #pragma omp single
    {
        // This code will be executed by only one thread (not necessarily the master thread)
    }
}
The `master` directive is similar to the `single` directive, but it specifies that the block of code should be executed by the master thread (thread 0) in a parallel region.
The usage is the same:

```c
#pragma omp parallel
{
    #pragma omp master
    {
        // This code will be executed by the master thread (thread 0)
    }
}
```

## Synchronization
You may want to share and change variables between threads.
In this case, you need to synchronize the threads to avoid data races.
To do this, you can use the `barrier` directive, which forces all threads to wait until they have all reached the barrier before continuing execution. For example:

```c
#pragma omp parallel
{
    // Your parallel code here
}
```

You can also use the `critical` directive to specify a block of code that should be executed by only one thread at a time. This can be useful for protecting shared variables from being modified by multiple threads simultaneously. For example:

```c
#pragma omp parallel
{
    #pragma omp critical
    {
        // This code will be executed by only one thread at a time
    }
}
```

You can also give names to the critical sections to allow multiple critical sections to exist in the same parallel region. For example:

```c
#pragma omp parallel
{
    #pragma omp critical(my_critical_section)
    {
        // This code will be executed by only one thread at a time in the "my_critical_section" critical section
    }
    #pragma omp critical(my_other_critical_section)
    {
        // This code will be executed by only one thread at a time in the "my_other_critical_section" critical section
    }
}
```

## Reduction
The `reduction` clause is used to perform a reduction operation on a shared variable across all threads in a parallel region. This can be useful for computing sums, products, or other aggregate values. For example, to compute the sum of an array in parallel, you can use the following code:

```c
int sum = 0;
#pragma omp parallel for reduction(+:sum)
for (int i = 0; i < N; i++) {
    sum += array[i];
}
```

## Scheduling
OpenMP provides several scheduling options for distributing iterations in chunks.
The `schedule` clause can be used to specify how iterations of a loop should be divided among threads. The available scheduling options are:
- `static`: The iterations are divided into equal-sized chunks and assigned to threads in a round-robin fashion. This is the default scheduling option.
- `dynamic`: The iterations are divided into chunks of a specified size and assigned to threads as they become available. This can be useful for loops with varying iteration times.
- `guided`: Similar to dynamic scheduling, but the chunk size decreases over time. This can be useful for loops with decreasing iteration times.
- `auto`: The scheduling is determined by the compiler and runtime system. This can be useful for loops with unpredictable iteration times.

An example of using the `schedule` clause is shown below:

```c
#pragma omp parallel for schedule(dynamic, 4)
for (int i = 0; i < N; i++) {
    // Your loop code here
}
```