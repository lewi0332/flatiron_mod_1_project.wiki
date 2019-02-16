We used some statistical measures to gauge the confidence of our mean estimates. 

This code was listed by [nate](https://stats.stackexchange.com/users/27861/nate) [ on Stackoverflow](https://stats.stackexchange.com/questions/124096/two-samples-z-test-in-python)
```
def twoSampZ(X1, X2, mudiff, sd1, sd2, n1, n2):
    from numpy import sqrt, abs, round
    from scipy.stats import norm
    pooledSE = sqrt(sd1**2/n1 + sd2**2/n2)
    z = ((X1 - X2) - mudiff)/pooledSE
    pval = 2*(1 - norm.cdf(abs(z)))
    return round(z, 3), round(pval, 3)
```

However we could also use a similar method from the Stats library. 

We added a quick 'for' loop to quickly determine the score for each rating estimates. 

```
for i in cities:
    x1 =  df.rating[ (df.category == 'vegan') & (df.city == i)  ].mean()
    x2 =  df.rating[ (df.category == 'steak') & (df.city == i)  ].mean()
    sd1 = df.rating[ (df.category == 'vegan') & (df.city == i)  ].std()
    sd2 = df.rating[ (df.category == 'steak') & (df.city == i)  ].std()
    n1 =  df.rating[ (df.category == 'vegan') & (df.city == i)  ].count()
    n2 =  df.rating[ (df.category == 'steak') & (df.city == i)  ].count()
    print("\nThe Z score for "+ i +" is ", twoSampZ(x1, x2, 0, sd1, sd2, n1, n2))
```