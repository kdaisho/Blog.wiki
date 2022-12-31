```py
import pandas as pd
```

### Read a CSV file
```py
pd.read_csv(file_path)
```

### Drop a colomn
```py
data.drop('car name', axis='columns')
```
`axis=1` == `axis='columns'` \
`axis=0` == `axis='index'`

### Create dummy variables
We create 3 simple true or false columns with titles equivalent to "Is this car America?", "Is this car European?" and "Is this car Asian?". These will be used as independent variables without imposing any type of ordering between the three regions.
```py
data = pd.get_dummies(data, columns=['origin'])
```
Above function changes values of `origin` column from this,
```py
     model year   origin
0            70  america
1            70     asia
2            70  america
```
to this; simple `True` or `False` type value.
```py
     model year  origin_america  origin_asia  origin_europe
0            70               1            0              0  
1            70               0            1              0  
2            70               1            0              0
```

### Find non-digit values

```py
hpIsDigit = pd.DataFrame(data.horsepower.str.isdigit())
```
Print out `hpIsDigit` (type DataFrame)

```py
print(hpIsDigit.to_string())

     horsepower
0          True
1          True
2          True
3          True
4          True
5          False
6          True
7          True
```
So item of index 5 (`False`) is a non-digit value.