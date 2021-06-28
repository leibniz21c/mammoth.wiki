# Fast api Document

## 1.What is FastAPI
>FastAPI is a high performant web framework.   

## 2.FastAPI setting
### 2.1 FastAPI basic
**2.1.1 Install FasAPI**   
`$pip install fastapi`   
`$pip3 install fastapi`//this is for python version3
   
**2.1.2.For Fast Api production**   
`$pip install unicorn`	//python version2   
`$pip install hypercorn`   
   
*If you want to change python default version   
`$ln -s -f /usr/local/bin/python3.9 /usr/local/bin/python`   
And exit terminal, reopen it.   
   
Check version :   
`$python --version`     
`Python 3.9.5`   
   
**2.1.3Check fastapi**   
   
Create main.py   
*****************************   
from fastapi import FastAPI   
  app = FastAPI()   
  @app.get("/")   
 def read_root():    
    return {"Hello": "World"}
*****************************
Terminal   
`$ uvicorn main:app --reload `   
 check 127.0.0.1:8000   
   
   
### 2.2FastAPI For Docker
**2.2.1Create API DIR**   
`$mkdir project-name`   

**2.2.2Create Dockerfile**    
`$touch Dockerfile`   
Dockerfile
****************************
FROM python:3.7   

RUN pip install fastapi uvicorn   

EXPOSE 80   

COPY ./app /app   

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "80"]   
*****************************

**2.2.3Create docker-compse.yml**   
   
docker-compse.yml
****************************
version: '3'   
services:    
    core-api:    
        build: .    
        container_name: //container name   
        ports:    
            - "8000:8080"   
        volumes:    
            - ./app:/app   
****************************

**2.2.4Follow command terminal**   

`$ docker-compose up -d`   


**2.2.5Check container and run**   

`$ docker images`   
`$ docker ps`   
   
*https://www.youtube.com/watch?v=gVymPpepQco   
   
```zsh
$docker main:app --reload
```
   
and check 127.0.0.1:[yourport]/docs   
this is way to DocsUI
## FastAPI 