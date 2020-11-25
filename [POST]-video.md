## client <------> choleor-choreo
## Audio Choice with youtube url

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /choreo/video | send selected choreo_id for 6 requests |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
--> Remark :: intro/outro - 0 body - 1 <br>
--> request_n :: 1..6 (총 6개의 request)<br>
--> counter :: 0부터 시작<br>
--> selected_choreo_id :: intro는 없으므로 "X"를 명시적으로 넣어줄 것<br><br>


Intro (노래 구간 선택하고 다음 페이지로 넘어갈 때 = 첫 안무 선택 시 보내는 요청)<br>
** selected_choreo_id : "X" / remark : 0
```json
{
    "user_id": "faa7de24-2b15-11eb-8221-75022f022667",
    "selected_choreo_id": "X",
    "counter": 0,
    "remark": 0,
    "request_n": 1 (1..6) 
}

```

Body
```json
{
    "user_id": "faa7de24-2b15-11eb-8221-75022f022667",
    "selected_choreo_id": "X",
    "counter": 13,
    "remark": 1,
    "request_n": 1 (1..6) 
}
```

Outro (마지막 안무 선정 단계)
** remark 0<br>
```json
{
    "user_id": "faa7de24-2b15-11eb-8221-75022f022667",
    "selected_choreo_id": "abckdkq_14",
    "counter": 18,
    "remark": 1,
    "request_n": 1 (1..6) 
}

```
### 📧 Response Header
```
Content-Type: application/octet-stream
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "data":{
             choreo video (추후 streaming으로 전환)
            }
```

### 🤦 Access Failure (추후 보완)
```json
{
    "status": 400,
    "message": "Not found"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "Internal sever error"
}
```

### 🤦 Database Error
```json
{
    "status": 600,
    "message": "Database insertion failed"
}
```