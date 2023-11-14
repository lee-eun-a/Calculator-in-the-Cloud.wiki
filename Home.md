WelcomeWelcome to the Calculator-in-the-Cloud wiki!

# 개요
자바를 사용한 인터넷 계산 프로그램 개발  

## Requirements
< 요구조건 #1: 사칙연산 수행 (더하기, 빼기, 곱하기, 나누기)>  
< 요구조건 #2: 서버는 식 또는 오류 메시지로 응답>  
< 요구조건 #3dfdf: 서버는 한번에 여러 클라이언트를 처리 가능>  
< 요구조건 #4: 클라이언트는 서버 정보를 **구성 텍스트 파일로부터 읽기>  

# REPORT
![diagram](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/713f4262-695f-4c77-a3a3-d5031824cddb)  

# PROTOCOL
** _ADD_ **  
The ADD method requests to add two operands  
** _MIN_ **  
The MIN method requests to substract two operands  
** _MUL_ **  
The MUL method requests to multiply two operands  
** _DIV_ **  
The DIV method requests to divide two operands.  

## PROTOCOL Example
ADD -> ADD 5 3  
MIN -> MIN 4 3  
MUL -> MUL 7 8  
DIV -> DIV 8 4  

# OUTPUT (Screen Shots)
## 1. Client sends "ADD 3 5", "MIN 2 1", "MUL 1 9", "DIV 8 4" to server
** Server: **  
![image](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/b10ecfe3-a4b0-4f9e-ab08-a095a37fbf64)  
** Client: **  
![image](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/6fbe2a59-7bfd-4824-85e7-9bc6105c8455)  

## 2. Client sends "ADD 3 5 4" to server
** Server: **  
![image](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/516c84ba-5f29-49f3-967e-a8303b6ee4f2)  
** Client: **  
![image](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/ed70a65c-fca1-40ce-83cd-4d4474976bc5)  

## 3. Client sends "DIV 10 0" to server
** Server: **  
![image](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/4b855788-34f3-40f9-a27f-b9908cf5afb6)  
** Client: **  
![image](https://github.com/lee-eun-a/Calculator-in-the-Cloud/assets/112801546/6279c02e-4288-4334-b801-3f1196d76bff)  

