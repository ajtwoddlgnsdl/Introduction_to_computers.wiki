## sqlite3.exe 실행

<img width="1115" height="630" alt="스크린샷 2025-12-07 151437" src="https://github.com/user-attachments/assets/b63c5022-29ae-4864-90ae-3abe7fc020c6" />

## CREATE TABLE 실행 및 .table 확인

<img width="1115" height="626" alt="스크린샷 2025-12-07 151639" src="https://github.com/user-attachments/assets/3584876b-8f4e-45f9-a53d-63a1ad71378f" />

## INSERT 실행 및 SELECT 조회 결과

<img width="1108" height="625" alt="스크린샷 2025-12-07 151733" src="https://github.com/user-attachments/assets/c21451c9-4ec9-4284-b7e6-e24c5ee9883b" />

## .save 및 .open 실행

<img width="1110" height="623" alt="스크린샷 2025-12-07 151756" src="https://github.com/user-attachments/assets/59e0cdad-ee29-42e0-88a6-b746f96785bc" />

## 실습소감

# SQLite 실습 및 데이터베이스 원리 이해 보고서

* **스키마 정의:**
    `CREATE TABLE` 명령어를 사용하여 `department` 테이블을 생성하였다. 이때 학과 ID(`departid`)는 정수형(`int`), 학과명(`name`)은 문자열(VARCHAR) 등 데이터의 성격에 맞는 타입을 지정하였으며, `PRIMARY KEY` 제약 조건을 설정하여 데이터의 기틀을 마련했다.

* **데이터 조작:**
    `INSERT` 문을 통해 생성된 테이블에 실제 학과 데이터를 삽입하고, `SELECT` 문을 사용하여 저장된 데이터가 정상적으로 조회되는지 확인하는 CRUD(Create, Read) 과정을 익혔다.

* **무결성 확인:**
    데이터 삽입 도중 이미 존재하는 `departid` 값인 '1'을 중복 입력하여 `UNIQUE constraint failed` 런타임 에러를 확인했다. 이를 통해 중복된 키 값을 허용하지 않는 데이터베이스의 제약 조건이 실제로 어떻게 작동하는지 확인하였다.

> 위 3개의 과정을 직접 해보니 SQL 문법과 데이터베이스의 기본적인 동작 원리를 글로 공부하는 것보다 더 직관적으로 알 수 있게 되었다.