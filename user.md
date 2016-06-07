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
		"email": "test@test.com",
		"encrypted_password": "am91bmdzaWtteXNlYXQ=",
		"nickname": "joungsik",
		"gender": "M",
		"phone": "01012345678",
		"birthday": 1465208972680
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
200 / 400 / 404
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

### Sign out