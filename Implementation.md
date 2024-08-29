# File Mapping

It was determined that the [file mapping](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping) in the process address space would be a superior approach to reading from the file. The use of file mapping enables a program to operate with a substantial data file without the necessity of mapping the entirety of the file into memory. Furthermore, the ability to access the shared mapped page by multiple threads is an additional benefit.

![image](https://github.com/user-attachments/assets/73984ce0-5c8f-494d-a49e-abeccc09dd5b)

The entirety of the solution is contained within the [`File_mapping`](https://github.com/mukanovaz/statistical-distribution-identifier/blob/master/src/file_mapping.cpp) class. This class is responsible for mapping a file into memory and distributing it among the computational threads.

# First solution

In the initial mapping and processing of the file, it was determined that dividing the file into smaller blocks for processing would be the most efficient approach. The program proceeded to map each smaller part of the file in turn, splitting it between threads. However, this solution presented several challenges. The primary issue was the significant time required to load the file from a HDD-type disk (see figure below). 

![image](https://github.com/user-attachments/assets/b5cf4c3a-d6e8-49f2-9f7d-e4fdf5102fe3)


