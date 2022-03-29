# API
Test the token creation for logging in

- Switch branch to "unittest"
- Start the docker container 
- Tested for Python version ```3.10.2```
- Navigate to bikeminer/api_bikeminer
- ```pip install -r requirements.txt``` 
- ```uvicorn sql_app.main:app --reload --port 1234```
- Navigate into sql_app
- ```pytest```