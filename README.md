# EXP 2: Fitting Poisson distribution

**Date:** 28/10/2026

## Aim

To fit Poisson distribution for the arrival of objects per minute from the feeder

## Software Required

Python and Visual component tool

## Theory

The Poisson distribution is the discrete probability distribution of the number of events occurring in a given time period, given the average number of times the event occurs over that time period.

If $\lambda$ is mean, then the probability mass function of Poisson distribution is

$$
P(X = x) = e^{-\lambda} \frac{\lambda^x}{x!}, \quad x = 0, 1, 2 \dots
$$

1. An event can occur any number of times during a time period.
2. Events occur independently.
3. The rate of occurrence is constant.
4. The probability of an event occurring is proportional to the length of the time period.

## Procedure

1. Compute $\text{mean} = \frac{\sum fx}{N}, \quad N = \sum f$.
2. Calculate the expected frequencies from the probability mass function

   ```math
   P(X = x) = e^{-\lambda} \frac{\lambda^x}{x!}, \quad x = 0, 1, 2, \dots
   ```

3. Calculate the expected frequencies

   ```math
   N \times P(X = x), \quad x = 0, 1, 2, \dots n
   ```

4. Calculate $\chi^2 = \sum \frac{(O - E)^2}{E}$, where $O$ and $E$ are observed and expected frequencies
5. Test $\chi^2$ at 1% level of significance and write the conclusion

## Program

```python
import numpy as np
import math
import scipy.stats
L=[int(i) for i in input().split()]
N=len(L); M=max(L)
X=list();f=list()
for i in range (M+1):
    c = 0
    for j in range(N):
        if L[j]==i:
            c=c+1
    f.append(c)
    X.append(i)
sf=np.sum(f)
p=list()
for i in range(M+1):
    p.append(f[i]/sf)
mean=np.inner(X,p)
p=list();E=list();xi=list()
print("X P(X=x) Obs.Fr Exp.Fr xi")
print("---------------------------")
for x in range(M+1):
    p.append(math.exp(-mean)*mean**x/math.factorial(x))
    E.append(p[x]*sf)
    xi.append((f[x]-E[x])**2/E[x])
    print("%2.2f %2.3f %4.2f %3.2f %3.2f"%(x,p[x],f[x],E[x],xi[x]))
print("---------------------------")
cal_chi2_sq=np.sum(xi)
print("Calculated value of Chi square is %4.2f"%cal_chi2_sq)
table_chi2=scipy.stats.chi2.ppf(1-.01,df=M)
print("Table value of chi square at 1 level is %4.2f"%table_chi2)
if cal_chi2_sq<table_chi2:
    print("The given data can be fitted in poisson Distribution at 1% LOS")
else:
    print("The given data cannot be fitted in Poisson Distribution at 1% LOS")
```

## Output

![Output](output.png)

## Results

The Poisson distribution is fitted for the objects arrived from feeder per minute and the data is tested using Chi-square test.
