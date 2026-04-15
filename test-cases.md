# API Test Cases

## POST /login

### TC-001 Valid login
Request:
{
"email": "test@test.com",
"password": "123456"
}
Expected:
Status: 200 OK
Token returned

### TC-002 Invalid password
Request:
{
"email": "test@test.com",
"password": "wrong"
}
Expected:
Status: 401 Unauthorized

### TC-003 Empty email
Request:
{
"email": "",
"password": "123456"
}
Expected:
Status: 400 Bad Request

### TC-004 Empty password
Request:
{
"email": "test@test.com",
"password": ""
}
Expected:
Status: 400 Bad Request

### TC-005 Missing fields
Request:
{
}
Expected:
Status: 400 Bad Request
