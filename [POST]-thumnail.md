## client <------> thumbnail
## Give thumbnail for each choreography videos

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /choreo/thumbnail | send images for each choreo_id |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
--> user_id :: user id
--> request_n :: 1..6 (총 6개의 request)<br>
--> counter :: 현재 진행되고 있는 단계<br><br>


```json
{
    "user_id": "faa7de24-2b15-11eb-8221-75022f022667",
    "counter": 18,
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
             image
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