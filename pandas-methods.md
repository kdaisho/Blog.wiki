```py
import pandas as pd
```
Read a CSV file
```py
pd.read_csv(file_path)
```

Drop a colomn
```py
data.drop('car name', axis='columns')
```
`axis=1` == `axis='columns'` \
`axis=0` == `axis='index'`

Get dummy data
```py
data = pd.get_dummies(data, columns=['origin'])
```
from this
```py
     model year   origin
0            70  america
1            70     asia
2            70  america
```
to this
```py
     model year  origin_america  origin_asia  origin_europe
0            70               1            0              0  
1            70               0            1              0  
2            70               1            0              0
```