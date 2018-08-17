# API-CALL-SERVER

* Circuit Breaker 발동 응답은 Hystrix 도입 시에만 발생

## 회원 조회

| 메소드 | 경로                  | 짧은 설명             |
| ------ | --------------------- | --------------------- |
| GET    | /api/users/{user_idx} | 회원 번호로 회원 조회 |

### 응답 바디

#### 회원 조회 성공

```json
{
    "resultCode": 2000,
    "resultMessage": "Success Find User",
    "result": {
        "name": "배다슬",
        "email": "dsbae@smilegate.net",
        "user_idx": 1
    }
}
```
#### 회원 조회 실패

```json
{
    "resultCode": 4040,
    "resultMessage": "Not Find User",
    "result": null
}
```
#### Circuit Breaker 발동

```json
{
    "resultCode": 5030,
    "resultMessage": "Service Unavailable",
    "result": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "resultCode": 5000,
    "resultMessage": "Fail",
    "result": null
}
```
------
## 회원 등록

| 메소드 | 경로       | 짧은 설명 |
| ------ | ---------- | --------- |
| POST   | /api/users | 회원 등록 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "name": "배다슬",
    "email": "dsbae@smilegate.net",
}
```

### 응답 바디

#### 회원 등록 성공

```json
{
    "resultCode": 2010,
    "resultMessage": "Success Save User",
    "result": {
        "user_idx": 2,
        "name": "bghgu",
        "email": "dsbae@smilegate.net"
    }
}
```
#### 회원 등록 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail Save User",
    "result": null
}
```
#### Circuit Breaker 발동

```json
{
    "resultCode": 5030,
    "resultMessage": "Service Unavailable",
    "result": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "resultCode": 5000,
    "resultMessage": "Fail",
    "result": null
}
```
------
## 회원 정보 수정

| 메소드 | 경로                  | 짧은 설명             |
| ------ | --------------------- | --------------------- |
| PUT    | /api/users/{user_idx} | 회원 번호로 회원 조회 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "name": "baedaseul",
    "email": "dsbae@naver.com",
}
```

### 응답 바디

#### 회원 정보 수정 성공

```json
{
    "resultCode": 2040,
    "resultMessage": "Success Update User",
    "result": {
        "user_idx": 1,
        "name": "baedaseul",
        "email": "dsbae@naver.com"
    }
}
```
#### 회원 정보 수정 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail Update User",
    "result": null
}
```
#### Circuit Breaker 발동

```json
{
    "resultCode": 5030,
    "resultMessage": "Service Unavailable",
    "result": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "resultCode": 5000,
    "resultMessage": "Fail",
    "result": null
}
```
------
## 회원 삭제

| 메소드 | 경로                  | 짧은 설명             |
| ------ | --------------------- | --------------------- |
| DELETE | /api/users/{user_idx} | 회원 번호로 회원 삭제 |

### 응답 바디

#### 회원 삭제 성공

```json
{
    "resultCode": 2040,
    "resultMessage": "Success Delete User",
    "result": null
}
```
#### 회원 삭제 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail delete User",
    "result": null
}
```
#### Circuit Breaker 발동

```json
{
    "resultCode": 5030,
    "resultMessage": "Service Unavailable",
    "result": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "resultCode": 5000,
    "resultMessage": "Fail",
    "result": null
}
```
------