# Original idea

I originally planned to use the [Kolmogorov–Smirnov test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) to solve the term paper. During the actual implementation, I ran into the problem that similar methods like "Goodness of fit tests" are not suitable for estimating probability distributions. One cannot use these tests to determine the parameters of the distribution that were used to generate the 
dataset. This point of the assignment would not be met:

> The program outputs the values _representing the distribution_ and the explanation of the result.

In addition, the "Kolmogorov-Smirnov test" algorithm requires sorting the data, which is a complex task for a large data set.