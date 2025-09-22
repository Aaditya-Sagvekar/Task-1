Checked for missing values:
Used df.isnull().sum() to identify columns with null values.
Filled or handled missing values where necessary.
Removed duplicate records:
Applied df.drop_duplicates(inplace=True) to remove duplicate rows from the dataset.
Data type conversion:
Converted the age column to integer type using df = df.astype({'age':'int32'}) for consistency and proper calculations.
Standardized data formats:
Ensured all columns have consistent data types and formatting for smooth analysis.
