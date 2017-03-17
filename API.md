#### POST `/user/login`

request
```json
{
	"username": string,
	"password": string
}
```

response 
```
{
	"code": 200,
	"data": string
}
```
把`data`里的字段存到浏览器`cookie`里的`token`字段，每次请求的时候带上这个`cookie`

#### POST `/assignment/<string:assignment_id>/<string:problem_id>`

```json
{
	"answers":[
		{
			"question_id": string,
			"text": string
			}
	]
}
```

#### POST `/manage/user/create`

```json
{
	"username": string,
	"password": string,
	"role": "student"|"ta"|"admin"
}
```

#### POST `/manage/create/assignment`

```json
{
	"name": string,
	"begin_at": "2017-01-01T01:34:46",
	"end_at": "2017-01-02T01:34:46",
	"visible": bool
}
```

#### POST `/manage/create/problem/<string:assignment_id>`

```json
{
	"order": int,
	"ptext": string,
	"qtexts": [string]
}
```

#### POST `/assignment/<string:assignment_id>/<string:problem_id>`

```json
{
	"answers":[
		{
			"question_id": string,
			"text": string
			}
	]
}
```