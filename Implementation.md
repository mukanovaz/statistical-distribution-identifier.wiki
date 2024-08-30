# File Mapping

It was determined that the [file mapping](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping) in the process address space would be a superior approach to reading from the file. The use of file mapping enables a program to operate with a substantial data file without the necessity of mapping the entirety of the file into memory. Furthermore, the ability to access the shared mapped page by multiple threads is an additional benefit.

![image](https://github.com/user-attachments/assets/73984ce0-5c8f-494d-a49e-abeccc09dd5b)

The entirety of the solution is contained within the [`File_mapping`](https://github.com/mukanovaz/statistical-distribution-identifier/blob/master/src/file_mapping.cpp) class. This class is responsible for mapping a file into memory and distributing it among the computational threads.

# First solution

In the initial mapping and processing of the file, it was determined that dividing the file into smaller blocks for processing would be the most efficient approach. The program proceeded to map each smaller part of the file in turn, splitting it between threads. However, this solution presented several challenges. The primary issue was the significant time required to load the file from a HDD-type disk (see figure below). 

![image](https://github.com/user-attachments/assets/b5cf4c3a-d6e8-49f2-9f7d-e4fdf5102fe3)

The blocks mapped in the initial attempt were not present in the random-access memory (RAM) during the first execution of the program. Consequently, the threads were required to wait unnecessarily for a memory page to be relocated from the storage device. Subsequent runs of the program exhibited a notable reduction in execution time (see illustration below), although the objective of the program is not to be executed multiple times.

![image](https://github.com/user-attachments/assets/aa5f5509-6222-47fb-95fc-6662298da4fd)

The second disadvantage was that my sequential solution, which mapped the whole file at once, was always faster. Since parallelization should speed up the computation, not slow it down, I decided to solve the problem in a different way.

# First optimization attempt


