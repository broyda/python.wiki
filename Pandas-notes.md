# Notes on Pandas
```python
df.shape  
df.info()
df['email'] vs df.email # its better to use bracket notation because their may be an attribute in df named email

# Access indexed location
df.iloc(0)

# Data structure of a dataframe is kind of transposed as iloc([0,2]) shows first column, second column, 
# third column and so on

Below is saying, give me the first and last name of second and third rows
df.loc[[1, 2], ['first', 'last']]

# List slicing (12 to 18th row)
df.loc[12:18, ['first', 'last']]

```
# Indexes
```Python
# Why setting index is important?
df.set_index('email')
df.index

# We wont be able to do the below (search by email) had we not set an index on this column
df.loc('hstjldj@gmail.com')

Also, if after setting the index as above, we do a:
df.loc(2)
We will get a type error!

But 
df.iloc(2) will still work...

what if we want to reset and check using the old default index  
df.reset_index(inplace=True)
df.loc(0) will work this time around

```

# Transform from dataframe to other formats

```python
# JSON
# Save json in list format (instead of the default dictionary format with pretty print)
india_df.to_json('data/modified.json', orient='records', lines=True)

# SQL
# Replace existing table data (if it exist already. Without if_exists, in case the table exists, 
# it will throw an error)
india_df.to_sql('sample_table', engine, if_exists='replace')

# Read using a specific query
sql_df = pd.read_sql_query('SELECT * FROM sample_table', engine, index_col='Respondent')


```

# Filter data
```python
Find mean, max and min of a distance column
df.groupby('store').agg({'Distance' : ['mean', 'max', 'min']})

```
