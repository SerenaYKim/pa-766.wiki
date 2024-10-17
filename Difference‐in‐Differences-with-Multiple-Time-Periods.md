The content of this tutorial is from [Getting Started with the did Package](https://bcallaway11.github.io/did/articles/did-basics.html)

Dataset to be used in this tutorial can be found in [this directory](https://drive.google.com/open?id=14v1SY7YtIWon5B6cGIVQNRMcbFmkzL2Z&usp=drive_fs).

### Install packages 

```
install.packages("did")
```

```
library(did)
```

### Descriptive Statistics

```
install.packages("psych")
library(psych)
```

Check the variables: 
```
describe(mpdta)
```


### Group-Time Average Treatment 
```
mw.attgt <- att_gt(yname = "lemp",             # The outcome variable
                   gname = "first.treat",      # Group variable (time when treatment started)
                   idname = "countyreal",      # Unit identifier (county-level data)
                   tname = "year",             # Time variable (years in the dataset)
                   xformla = ~1,               # No covariates included (just a constant)
                   data = mpdta                # The dataset being used
                   )
```
To summarize the results: 

```
# summarize the results
summary(mw.attgt)
```


### Ploting the results 

```
ggdid(mw.attgt, ylim = c(-.3,.3))
```
