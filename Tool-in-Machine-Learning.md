# Data Preparation
1. Convert PDF to text file (with indentations intact): xpdf
2. Merge texts which are phonetically similar: OpenRefine  
3. Pandas profiling: Provides a summary matrix of correlations, helps to capture outliers  
* Profile Report Generation: Generate an HTML report with a single line of code using ProfileReport.
* Descriptive Statistics: View detailed descriptive statistics such as variance, standard deviation, and kurtosis.
* Outlier Detection: Identify and analyze outliers within the dataset.
* Correlation Analysis: Understand how variables are correlated with each other using visual representations.
* Handling Missing Values: Get insights on missing data and decide on imputation or removal strategies.
* Initial Data Insights: Use the report to gather early warnings and insights before starting the data cleaning and modeling process.

## Common data transformations
1. Find and replace a term - a special case would be replace a term by blank  
2. Changing data format - for example changing text to number format  
3. Removing Extra Spaces: Use the TRIM function to clean up unnecessary spaces in text. See whether spaces are before, after or inline within the text  
4. Identifying and Removing Blank Cells: Highlight and delete entire rows with blank cells using the "Go To Special" function.  
5. Removing Duplicates: Use the "Remove Duplicates" feature to eliminate duplicate entries, demonstrated with country names.  
6. Excel's text to column functionality can be used as a pipeline to parse out data into different columns by iteratively using the text to col functionality (and using delimiters carefully). Watch the video  
7. Function to extract day, month (in mm format) and year from a string date  
8. Excels convert to table function is helpful to tablularize the data  - the downstream processing becomes simpler  
9. Multi-select capability of VS Code helps in selecting patterns which can then be pasted in a different file. Plus the tool offers functions to sort ascending etc.  
* Format JSON files
* Find all and multiple cursors to extract specific fields
* Sort lines
* Delete duplicate lines
* Replace text with multiple cursors  
