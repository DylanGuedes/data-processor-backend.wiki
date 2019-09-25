Although you may decide for different formats for the processing results made by DataProcessor, we strongly recommend you to use `parquet` format. If that's the case, you may load DataProcessor results on Pandas, through the following code:
```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
df = pd.read_parquet("/tmp
/5-6-2019-13-59-52.parquet")
``` 
Then, you will be able to use Pandas code to analyze the processing results!