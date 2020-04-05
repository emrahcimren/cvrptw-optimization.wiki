Convert pandas data frame to dictionary. 

```
df.set_index("ID", drop=True, inplace=True)
dictionary = df.to_dict(orient="index")
```
