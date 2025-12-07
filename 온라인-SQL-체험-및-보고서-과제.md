# 실습 환경
> sqltest.net 접속이 안되어서 db-fiddle.com에서 진행

<img width="718" height="254" alt="image" src="https://github.com/user-attachments/assets/7b883ce2-e36b-4eec-9201-cfebba435ad2" />

> db-fiddle.com 실습 환경
<img width="1271" height="637" alt="image" src="https://github.com/user-attachments/assets/d6842bc6-4e9c-4d00-a8b7-aedf00a0eb50" />

# SQL 실행 결과

### A-1. 구조 확인

<img width="1053" height="952" alt="image" src="https://github.com/user-attachments/assets/90a452f1-fc70-4ce6-9e2b-180af25a67d0" />

### A-2. 전체 조회

<img width="1051" height="800" alt="image" src="https://github.com/user-attachments/assets/1af9750a-cc84-4550-876c-a99890b2c0cd" />

### B-1. 데이터 입력 (INSERT)

<img width="1052" height="821" alt="image" src="https://github.com/user-attachments/assets/51ce86e7-678d-40bc-843a-0133517d132c" />

### B-2. 데이터 수정 (UPDATE)

<img width="1049" height="816" alt="image" src="https://github.com/user-attachments/assets/5ebbac8b-6c58-4310-90b1-965ccc0b6e2d" />

### B-3. 데이터 조회 (SELECT 조건)

<img width="1050" height="778" alt="image" src="https://github.com/user-attachments/assets/7c1f4b81-98a7-42cb-85d9-8d60d545bfe2" />

### B-4. 데이터 삭제 (DELETE)

<img width="1050" height="775" alt="image" src="https://github.com/user-attachments/assets/12240c17-1f70-49f9-ba32-ec9b9a950bde" />

# 개념 정리

## 1. 관계 스키마 vs. 속성
**속성(Attribute)** 은 테이블을 구성하는 세로줄, 즉 '열(Column)' 하나하나를 의미한다. 예를 들어 학생 테이블에서 '이름'이나 '학번' 같은 데이터의 항목이 바로 속성이다.

반면 **관계 스키마(Relation Schema)** 는 테이블의 이름과 그 테이블에 어떤 속성들이 포함되어 있는지 정의한 **'전체적인 설계도(구조)'** 를 말한다. 쉽게 말해, 속성이 건물을 짓는 자재라면 관계 스키마는 건물의 도면이라고 이해할 수 있다.

## 2. DROP vs. DELETE
실습을 통해 확인해 본 결과, **DELETE**는 데이터 조작어(DML)로서 테이블의 틀은 그대로 남겨두고 그 안에 저장된 **데이터(튜플)만 삭제**하는 명령어이다.

반면 **DROP**은 데이터뿐만 아니라 테이블의 구조와 정의까지 통째로 날려버리는 명령어이다. 비유하자면 **DELETE는 공책에 쓴 글씨만 지우개로 지우는 것이고, DROP은 공책 자체를 갖다 버리는 것**과 같아서, DROP 후에는 테이블 자체가 조회되지 않는다는 차이점이 있다.