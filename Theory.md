# Original idea

I originally planned to use the [Kolmogorov–Smirnov test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) to solve the term paper. During the actual implementation, I ran into the problem that similar methods like "Goodness of fit tests" are not suitable for estimating probability distributions. One cannot use these tests to determine the parameters of the distribution that were used to generate the 
dataset. This point of the assignment would not be met:

> The program outputs the values _representing the distribution_ and the explanation of the result.

In addition, the "Kolmogorov-Smirnov test" algorithm requires sorting the data, which is a complex task for a large data set.


# The main idea

My second idea was to create a two-pass program that would collect statistics in the first pass and build a histogram of the data in the second pass. The statistics are necessary in order to compute the distribution parameters in the following steps, the histogram itself, and also to find the error between the observed and expected frequency of the data using the "Residual sum of squares" method.

# Maximum likelihood estimation

Maximum likelihood estimation (MLE) is an estimation method that allows us to use a sample to estimate the parameters of the probability distribution that generated the data.
The purpose of MLE is to estimate the true parameter $\Theta$ that is associated with the unknown distribution that was used to generate the input data sample.
The formulas for each distribution that were used in this work look as follows:

## Normal distribution


$$\mu = \frac{1}{n}\sum_{i=1}^{n} x_i$$


$$
\sigma^2 = \frac{1}{n}\sum_{i=1}^{n} (x_i - \mu)^2
$$

$$
SD = \sqrt{\sigma^2}
$$

Where $\mu$ corresponds to the mean, $\sigma^2$ to the variance and $SD$ to the standard deviation ([Normal distribution - Maximum Likelihood Estimation](https://www.statlect.com/fundamentals-of-statistics/normal-distribution-maximum-likelihood)).

## Exponential distribution

$$
\lambda = \frac{n}{\sum_{i=1}^{n} x_i}
$$

Where $\lambda$ is a parameter of the exponential distribution, which must correspond to $\lambda > 0$ according to the definition of the distribution. ([Exponential distribution - Maximum Likelihood Estimation](https://www.statlect.com/fundamentals-of-statistics/exponential-distribution-maximum-likelihood))

The mean ($Mean$) and standard deviation ($SD$) for an exponential distribution are calculated as follows:

$$
Mean = min(X_1, X_2, \cdots , X_n)
$$

$$
SD={\frac{1}{n}\sum_{i=1}^{n} x_i - min(X_{1}+X_{2}+\cdots +X_{n})}
$$

## Poisson distribution

$$
\lambda = \frac{1}{n}\sum_{i=1}^{n} x_i
$$

Where $\lambda$ is the mean of the distribution and must correspond to $\lambda > 0$ according to the definition of the distribution. ([Poisson distribution - Maximum Likelihood Estimation](https://www.statlect.com/fundamentals-of-statistics/Poisson-distribution-maximum-likelihood))

## Uniform distribution

$$
a = Mean = min(X_1, X_2, \cdots , X_n)
$$

$$
b = max(X_1, X_2, \cdots , X_n)
$$

$$
SD = b - a
$$

Where $X_1 .. X_n$ are random data. The parameters of the uniform distribution correspond to the minimum (a) and maximum (b) values of the data.



# Probability density

In probability theory, the probability density is the function whose integration over any sample yields the relative probability. If ${\displaystyle \rho (x)}$ is the probability density of a continuous random variable ${\displaystyle X}$, then:

$$
\int _{\Omega }\rho (x){\mathrm {d}}x=1\,
$$

where ${\displaystyle \Omega }$ is the defining domain of ${\displaystyle X}$. For values of ${\displaystyle x}$ outside the definitional domain of ${\displaystyle \Omega }$, the probability density is zero, so ${\displaystyle \rho (x)=0}$ for ${\displaystyle x\notin \Omega }$.

Next, the probability density functions for each distribution that have been used in this paper will be shown.

## Probability density for normal distribution

$$
f(x) = \frac{e^{- X^2 / 2}}{\sqrt{2 \pi}}
$$

## Probability density for exponential distribution

$$
f(x) = e^{- X}
$$

## Probability density for uniform distribution

$$
f(x) = 1
$$

## Probability density for the Poisson distribution

$$
f(x) = \frac{e^{-mu} \mu^X}{X!},
$$

where $\mu$ is the mean of the Poisson distribution and $X$ is a random value.

# Frequency histogram

A frequency histogram is a graphical representation of the distribution of data using a bar chart with bars of equal width, expressing the width of the intervals (classes), with the height of the bars expressing the frequency of the observed variable in a given interval. It is important to choose the correct interval width, as an incorrect interval width can reduce the information value of the chart.

![image](https://github.com/user-attachments/assets/4d446433-f553-4b6f-9c3b-62d73546697a)

In this paper, I use a constant histogram width, which I calculate for continuous distributions by using the following formula

$$
binCount = log(n) + 2
$$

$$
w = (max - min) / binCount
$$

and for the discrete (Poisson distribution):

$$
binCount = max - min
$$

$$
w = 1,
$$

where $binCount$ is the number of columns in the histogram and $w$ is the column width.

# Density histogram

A density histogram differs from a frequency histogram in that its columns show units that make the sum of all column values equivalent to 1 ([https://math.stackexchange.com/questions/2666834/what-is-the-difference-between-frequency-and-density-in-a-histogram](Difference between Frequency and Density in a Histogram)). This allows values to be compared with the probability density function (PDF) of the distribution, whose integral is also equal to 1.

If $f_i$ is the frequency of the i-th column, then its relative frequency is $r_i=f_i/n$, where $n$ is the size of the observed data. Its density is then $d_i=r_i/w_i$, where $w_i$ is its width. 
The formula for converting a frequency histogram to a density histogram is:

$$
d_i = f_i/w_i/n
$$

![image](https://github.com/user-attachments/assets/f10a5f9d-ea5c-4c53-a7e7-029b60aec6a3)

# Residual sum of squares (RSS)
In statistics, the [Residual sum of squares](https://en.wikipedia.org/wiki/Residual_sum_of_squares) is the sum of the squares of the differences between the data and the estimation model, in our case the assumed distribution. The smaller the RSS value, the smaller the difference between the observed and expected data. This value is used as an optimal criterion for parameter and model selection (probability distribution).

$$RSS = \sum_{i=1}^{n}(y_i - f(x_i))^2$$

Where $y_i$ is followed by $d_i$ (see section [Theory#density-histogram](Density histogram)) and $f(x_i)$ is followed by the probability density function (see section [Theory#probability-density](Probability density)).