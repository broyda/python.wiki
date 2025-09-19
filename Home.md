Welcome to the python wiki!

## List all Python versions 
```
py -0
```
Output:  
-3.12-64 *  
-3.11-64  

## Run script with Python 3.11  
```
py -3.11 script.py
```

## Run code in a virtual environment
```
py -3.11 -m venv myenv
myenv\Scripts\activate
```
Now any python or pip inside this environment will use Python 3.11.  
Start the backend  
```
uvicorn main:app --reload --port 8000
```


