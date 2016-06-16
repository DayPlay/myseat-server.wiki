## User API

### Sign up

<table>
<tr>
<td>Description</td>
<td>유저가입 API</td>
</tr>
<tr>
<td>API</td>
<td>POST http://52.193.21.34/sign_up</td>
</tr>
<tr>
<td>Request Header</td>
<td>
Content-Type: application/json
</td>
</tr>
<tr>
<td>POST DATA</td>
<td>
<pre>
{
	"user": {
		"email": "test2@test.com",
		"encrypted_password": "am91bmdzaWtteXNlYXQ=",
		"nickname": "joungasdsik2",
		"gender": "M",
		"phone": "01012345678",
		"birthday": 1465208972680,
		"is_admin": true,  // admin 일때만! 생략해도 괜찮음
		"is_partner": true // partner 일때만! 생략해도 괜찮음
	}
}
</pre>
</td>
</tr>
<tr>
<td>
Response Header
</td>
<td>
200
</td>
</tr>
<tr>
<td>
Response
</td>
<td>
<pre>
{
    "user": {
        "id": 17,
        "email": "test@test.com",
        "nickname": "joungasdsik",
        "auth_token": "0df8ce8b-889c-44d4-8c4b-1739088eea8a"
    }
}
</pre>
</td>
</tr>
</table>

### Sign in
<table>
<tr>
<td>Description</td>
<td>유저 로그인 API</td>
</tr>
<tr>
<td>API</td>
<td>POST http://52.193.21.34/sign_in</td>
</tr>
<tr>
<td>Request Header</td>
<td>
Content-Type: application/json
</td>
</tr>
<tr>
<td>POST DATA</td>
<td>
<pre>
{
	"user": {
		"user_id": 15,
		"auth_token": "075c08be-9380-4d79-a279-9b4e2a981549"
	}
}
</pre>
</td>
</tr>
<tr>
<td>
Response Header
</td>
<td>
200 OK / 400 Bad Request / 404 Not Found
</td>
</tr>
<tr>
<td>
Response
</td>
<td>
<pre>
200
{
    "user": {
        "id": 15,
        "email": "tjstlr2010@gmail.com",
        "nickname": "joungsik",
        "auth_token": "075c08be-9380-4d79-a279-9b4e2a981549"
    }
}

400
{
    "msg": "give me user info"
}

404
{
    "msg": "not fount user"
}
</pre>
</td>
</tr>
</table>
### Sign out
<table>
<tr>
<td>Description</td>
<td>유저 로그아웃 API</td>
</tr>
<tr>
<td>API</td>
<td>POST http://52.193.21.34/sign_out</td>
</tr>
<tr>
<td>Request Header</td>
<td>
Content-Type: application/json
</td>
</tr>
<tr>
<td>POST DATA</td>
<td>
<pre>
{
	"user": {
		"user_id": 15,
      	"auth_token" : "075c08be-9380-4d79-a279-9b4e2a9815419"
	}
}
</pre>
</td>
</tr>
<tr>
<td>
Response Header
</td>
<td>
200 OK / 400 Bad Request / 404 Not Found
</td>
</tr>
<tr>
<td>
Response
</td>
<td>
<pre>
200
{
    "user": {
        "id": 15,
        "deleted_at": 1465396361
    }
}

400
{
    "msg": "give me user info"
}

404
{
    "msg": "not fount user"
}
</pre>
</td>
</tr>
</table>

### add part time job
<table>
<tr>
<td>Description</td>
<td>알바 가입 API</td>
</tr>
<tr>
<td>API</td>
<td>POST http://52.193.21.34/sign_up_part_time_job</td>
</tr>
<tr>
<td>Request Header</td>
<td>
Content-Type: application/json
</td>
</tr>
<tr>
<td>POST DATA</td>
<td>
<pre>
{
	"user": {
		"email": "test2@test.com",
		"encrypted_password": "am91bmdzaWtteXNlYXQ=",
		"nickname": "joungasdsik",
		"gender": "M",
		"phone": "01012345678",
		"birthday": 1465208972680,
                "work_place_id" : 10
	}
}
</pre>
</td>
</tr>
<tr>
<td>
Response Header
</td>
<td>
200
</td>
</tr>
<tr>
<td>
Response
</td>
<td>
<pre>
{
    "user": {
        "id": 17,
        "email": "test@test.com",
        "nickname": "joungasdsik",
        "auth_token": "0df8ce8b-889c-44d4-8c4b-1739088eea8a"
    }
}
</pre>
</td>
</tr>
</table>