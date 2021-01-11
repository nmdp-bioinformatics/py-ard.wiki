# Using py-ard from R
`py-ard` requires Python 3.8 or higher. Install Python using your package manager or from [Python Homepage](https://www.python.org/).
Install py-ard system-wise or in a virtual envrironment using `pip`.
```
pip install py-ard
```

## Install `reticulate` R package
The R library `reticulate` allows calling Python packages from R.
```
install.packages('reticulate')
```

## Use `py-ard` from R
Load `reticulate` library in R.
```
library(reticulate)
```

If using virtual environments, call `use_virtualenv` function.
```
use_virtualenv('~/py-ard/venv/')
```

Import `pyard` library and get the ARD python object. 
```
pyard <- import('pyard')
ard <- pyard$ARD()
reduced_alleles <- ard$redux_gl('A*01:01:01/A*01:AB', 'lgx')
``` 
Produces:
```
> reduced_alleles
[1] "A*01:01/A*01:01/A*01:02"
```

Methods can be called on the ard object using the `$` operator. Eg. can call `expand_mac` to get back a vector of expanded alleleles for a MAC code.
```
 > ard$expand_mac("A*03:AAAUY")
 [1] "A*03:01"   "A*03:01N"  "A*03:20"   "A*03:21N"  "A*03:26"   "A*03:37"   "A*03:45"   "A*03:78"  
 [9] "A*03:112"  "A*03:118"  "A*03:129N" "A*03:132"  "A*03:134"  "A*03:162N" "A*03:182" 
````
